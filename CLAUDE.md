# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目性质

这是一个 Claude Code **Skill 定义文件**（`Skill.md`），不是传统意义上的代码项目。它定义了「RedSkill Direct Install」这一 skill 的行为规范，用于通过小红书 RedSkill 后端 API 直接搜索、下载、校验、解压并安装 skill 到本地 workspace，无需依赖 `redskill CLI`。

## 项目结构

```
RedSkill Direct Install/
└── Skill.md          # 唯一的文件，包含完整的 skill 定义（frontmatter + workflow 文档）
```

## 核心 API

| 功能 | URL |
|------|-----|
| 搜索 | `https://edith.xiaohongshu.com/api/sns/v1/creator/red_skill/search_published_skills` |
| 下载 bundle | `https://edith.xiaohongshu.com/api/sns/v1/creator/red_skill/get_skill_bundle` |

响应格式统一为 `{code, success, msg, data}` 信封结构。`code != 0` 或 `success == false` 视为业务失败。

## 关键变量

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `INSTALL_ROOT` | `./skills` | 安装根目录 |
| `TMPDIR` | `/tmp` | 临时下载目录 |
| `REDSKILL_DIRECT_INSTALL_ROOT` | - | 环境变量，可覆盖安装根目录 |

## 工作流程概览

1. **识别路径**：用户给出 identifier → 直接获取 bundle；用户只描述关键词 → 先搜索再让用户选择
2. **获取元数据**：调用 `get_skill_bundle` 获取 `zip_url`、`sha256`、`version`
3. **下载 + SHA256 校验**：`curl` 下载，`sha256sum` 校验，不匹配则终止
4. **安全解压**：防 zip-slip 路径穿越，拒绝含 `..` 或绝对路径的条目
5. **写入安装标记**：`.redskill-installed` JSON 文件，供卸载时校验
6. **卸载**：校验 `.redskill-installed` 中 identifier 匹配后删除

## 安全约束（必须遵守）

- SHA256 校验不可跳过，除非设 `REDSKILL_ALLOW_UNSIGNED_BUNDLE=1`（仅本地联调）
- zip 解压必须防路径穿越
- 卸载前校验安装标记中的 identifier 匹配
- 单次下载 zip 上限 10 MB
- 不触发小红书平台写入操作

## 修改此 skill

直接编辑 `Skill.md` 即可。修改后重新加载 skill（`/reload` 或重启 Claude Code）使变更生效。
