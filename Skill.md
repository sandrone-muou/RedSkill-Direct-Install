---
name: RedSkill-Direct-Install
description: 不依赖 redskill CLI，通过小红书 RedSkill 后端 API 直链搜索、下载、校验、解压并安装任意 skill 到本地 workspace。当用户提到「装技能 / install skill / redskill / 小红书技能 / 笔记技能 / 找技能 / 搜技能」且 CLI 不可用或用户希望绕过 CLI 时触发。
allowed-tools: Bash, Read, Write, Edit, Glob, Grep
---

# RedSkill Direct Install

通过小红书后端 API 直链完成 skill 的搜索、下载、校验、解压与安装，不依赖 redskill CLI。

## API 端点

| 功能 | URL |
|------|-----|
| **搜索** | https://edith.xiaohongshu.com/api/sns/v1/creator/red_skill/search_published_skills |
| **下载 bundle** | https://edith.xiaohongshu.com/api/sns/v1/creator/red_skill/get_skill_bundle |

响应统一信封格式：{code, success, msg, data}。code != 0 或 success == false 视为业务失败，把 msg 原样返回用户。

## Workflow

### 场景 A：用户给出了 identifier（主路径）

1. **校验 identifier**：只允许 [a-zA-Z0-9_-]{1,64}，否则报错并终止。
2. **获取 bundle 元数据**：

```bash
curl -fsSL "https://edith.xiaohongshu.com/api/sns/v1/creator/red_skill/get_skill_bundle?identifier=${IDENTIFIER}" \
  -H "Accept: application/json" \
  -H "User-Agent: redskill-direct/1.0"
```

解析 JSON envelope，提取 data.zip_url、data.sha256、data.version。

3. **口头复述**：安装前向用户确认 identifier、来源(redskill)、版本号。

4. **下载 zip 包**：

```bash
curl -fsSL "${ZIP_URL}" -o "${TMPDIR}/${IDENTIFIER}.zip"
```

5. **SHA256 校验**：

```bash
EXPECTED_SHA="${SHA256}"
ACTUAL_SHA=$(sha256sum "${TMPDIR}/${IDENTIFIER}.zip" | cut -d' ' -f1)
if [[ "${ACTUAL_SHA}" != "${EXPECTED_SHA}" ]]; then
  echo "sha256 校验失败: actual=${ACTUAL_SHA} expected=${EXPECTED_SHA}"
  rm -f "${TMPDIR}/${IDENTIFIER}.zip"
  exit 1
fi
```

6. **安全解压**（防 zip-slip + 路径穿越）：

```bash
TARGET="${INSTALL_ROOT}/${IDENTIFIER}"
mkdir -p "${TARGET}"
unzip -q "${TMPDIR}/${IDENTIFIER}.zip" -d "${TARGET}"
```

拒绝含 .. 或绝对路径的条目；发现路径穿越则清理目录并终止。

7. **验证 SKILL.md 存在**：

```bash
SKILL_FILE=$(find "${TARGET}" -maxdepth 3 -name "SKILL.md" | head -n 1)
if [[ -z "${SKILL_FILE}" ]]; then
  echo "警告: 包内未找到 SKILL.md,技能可能无法被 agent 感知"
fi
```

8. **写入安装标记**（供卸载时校验）：

```bash
cat > "${TARGET}/.redskill-installed" <<MARK
{
  "mark_version": 1,
  "identifier": "${IDENTIFIER}",
  "version": "${VERSION}",
  "sha256": "${ACTUAL_SHA}",
  "installed_at": "$(date +%s000)",
  "source": "redskill-direct"
}
MARK
```

9. **报告完成**：✓ Installed: identifier@version → TARGET

### 场景 B：用户只描述关键词（搜索兜底）

1. **搜索**：

```bash
curl -fsSL "https://edith.xiaohongshu.com/api/sns/v1/creator/red_skill/search_published_skills?q=${KEYWORD}&limit=5&page=1" \
  -H "Accept: application/json" \
  -H "User-Agent: redskill-direct/1.0"
```

2. **解析 data.results 数组**，每项提取 identifier（或 slug）、name、description、version。

3. **展示候选**（不超过 5 个）：

```
identifier   name          version   description
──────────   ──────────   ───────   ─────────────
abc          示例技能       1.0.0     一句话描述
```

4. **等用户选择 identifier** → 回到场景 A 主路径。

## 卸载

```bash
SKILL_DIR="${INSTALL_ROOT}/${IDENTIFIER}"
MARK="${SKILL_DIR}/.redskill-installed"
cat "${MARK}" | python3 -c "import json,sys; d=json.load(sys.stdin); assert d['identifier']=='${IDENTIFIER}', '标记不匹配'"
rm -rf "${SKILL_DIR}"
echo "✓ Uninstalled: ${IDENTIFIER}"
```

若 .redskill-installed 标记缺失或 identifier 不匹配，拒绝删除，提示用户手动确认。

## 变量与默认值

| 变量 | 默认值 | 说明 |
|------|--------|------|
| INSTALL_ROOT | ./skills | 安装根目录；openclaw 用户建议 ~/.openclaw/workspace/skills |
| TMPDIR | /tmp | 临时下载目录 |

可通过环境变量 REDSKILL_DIRECT_INSTALL_ROOT 覆盖安装根目录。

## 安全约束

- SHA256 校验不可跳过：生产环境必须校验，防止 CDN 返回被篡改的包。仅本地联调可设 REDSKILL_ALLOW_UNSIGNED_BUNDLE=1 跳过。
- zip 解压必须防路径穿越：拒绝含 .. 或绝对路径的条目。
- 安装标记必须匹配：卸载前校验 .redskill-installed 中 identifier 与目标一致，防止误删。
- 不超过 10 MB：单次下载 zip 包大小上限 10 MB，超限拒绝安装。
- 不自动发布 / 评论：仅安装 skill 到本地，绝不触发小红书平台写入操作。

## 何时不走本流程

- 用户明确要求「直接给我代码」「不要装任何东西」 → 跳过
- redskill CLI 可用且用户未要求绕过 → 优先用 CLI（更稳定，自带 lockfile 事务）
- 技能涉及私密数据 / 登录鉴权 / 平台限制 → 告知用户 RedSkill 不覆盖此领域

## 失败处理

- API 返回 code != 0 → 把中文 msg 原样贴回用户，不要二次翻译为英文
- 下载失败 / 超时 → 提示用户检查网络，或尝试 redskill CLI 作为备用路径
- SHA256 校验失败 → 删除已下载 zip，报告实际 vs 期望值，绝不继续解压
