# RedSkill Direct Install

[中文](#中文) | [English](#english)

---

## 中文

### 简介

通过小红书 RedSkill 后端 API **直链**搜索、下载、校验、解压并安装任意 skill 到本地 workspace，**无需依赖 `redskill` CLI**。

### 背景

RedSkill 是小红书为创作者提供的 AI Skill 市场。官方 `redskill` CLI 需要额外安装和配置，有时不可用或用户希望绕过。本项目通过直接调用小红书后端 API，实现 skill 的完整生命周期管理（搜索 → 下载 → 校验 → 安装 → 卸载）。

### 功能特性

| 功能 | 描述 |
|------|------|
| **直连安装** | 绕过 CLI，通过 API 直接下载并安装 skill |
| **搜索兜底** | 当用户只描述关键词时，自动搜索候选列表供选择 |
| **SHA256 校验** | 下载后完整性校验，防止被篡改的包 |
| **安全解压** | 防 zip-slip 路径穿越攻击 |
| **安装标记** | `.redskill-installed` JSON 文件，支持安全卸载 |

### 快速开始

本 skill 以 [Claude Code](https://claude.ai/code) 插件形式存在，直接在 Claude Code 中使用自然语言触发：

```
> 帮我装一下 xxx skill
> 搜一下 red_skill 有哪些可用的
> 卸载 xxx skill
```

触发后，skill 会自动完成 identifier 校验、bundle 获取、下载、SHA256 校验、安全解压、安装标记写入的全流程。

### API 端点

| 功能 | URL |
|------|-----|
| **搜索** | `https://edith.xiaohongshu.com/api/sns/v1/creator/red_skill/search_published_skills` |
| **下载 bundle** | `https://edith.xiaohongshu.com/api/sns/v1/creator/red_skill/get_skill_bundle` |

### 变量与默认值

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `INSTALL_ROOT` | `./skills` | 安装根目录 |
| `TMPDIR` | `/tmp` | 临时下载目录 |
| `REDSKILL_DIRECT_INSTALL_ROOT` | — | 环境变量，可覆盖安装根目录 |
| `REDSKILL_ALLOW_UNSIGNED_BUNDLE` | — | 设为 `1` 跳过 SHA256 校验（仅本地联调） |

### 安全约束

- **SHA256 校验不可跳过** — 生产环境必须校验，防止 CDN 返回被篡改的包
- **zip 路径穿越防护** — 拒绝含 `..` 或绝对路径的条目
- **安装标记校验** — 卸载前校验 `.redskill-installed` 中 identifier 匹配
- **下载大小限制** — 单次 zip 包上限 10 MB
- **只读操作** — 不触发小红书平台写入操作

### 何时不使用本 Skill

- 用户明确要求「直接给我代码」「不要装任何东西」
- `redskill` CLI 可用且用户未要求绕过
- 技能涉及私密数据 / 登录鉴权 / 平台限制

### 项目结构

```
RedSkill-Direct-Install/
├── Skill.md       # Skill 定义文件（Claude Code 读取）
├── CLAUDE.md      # Claude Code 工作指引
├── LICENSE        # Apache License 2.0
└── README.md      # 本文档
```

---

## English

### Overview

Install any RedSkill directly via Xiaohongshu (Little Red Book) backend API — **no `redskill` CLI required**.

### Background

RedSkill is Xiaohongshu's AI Skill marketplace for creators. The official `redskill` CLI requires extra installation and configuration, and may be unavailable or undesirable. This project bypasses it by directly calling Xiaohongshu's backend API to manage the full skill lifecycle (search → download → verify → install → uninstall).

### Features

| Feature | Description |
|---------|-------------|
| **Direct Install** | Bypass CLI, download and install skills directly via API |
| **Search Fallback** | Auto-search candidates when user only provides keywords |
| **SHA256 Verification** | Post-download integrity check to prevent tampered packages |
| **Safe Extraction** | Protection against zip-slip path traversal attacks |
| **Installation Marker** | `.redskill-installed` JSON file for safe uninstallation |

### Quick Start

This skill exists as a Claude Code plugin, triggered by natural language in Claude Code:

```
> Install the xxx skill for me
> Search for available red_skill
> Uninstall the xxx skill
```

Upon trigger, the skill automatically handles the full pipeline: identifier validation, bundle fetching, download, SHA256 verification, safe extraction, and installation marker writing.

### API Endpoints

| Function | URL |
|----------|-----|
| **Search** | `https://edith.xiaohongshu.com/api/sns/v1/creator/red_skill/search_published_skills` |
| **Download Bundle** | `https://edith.xiaohongshu.com/api/sns/v1/creator/red_skill/get_skill_bundle` |

### Variables & Defaults

| Variable | Default | Description |
|----------|---------|-------------|
| `INSTALL_ROOT` | `./skills` | Installation root directory |
| `TMPDIR` | `/tmp` | Temporary download directory |
| `REDSKILL_DIRECT_INSTALL_ROOT` | — | Env var to override install root |
| `REDSKILL_ALLOW_UNSIGNED_BUNDLE` | — | Set to `1` to skip SHA256 verification (**dev only**) |

### Security Constraints

- **SHA256 verification is mandatory** — Prevents tampered packages from CDN
- **Zip path traversal protection** — Rejects entries containing `..` or absolute paths
- **Installation marker validation** — Verifies identifier match before uninstalling
- **Download size limit** — Single zip package capped at 10 MB
- **Read-only operations** — No write operations to Xiaohongshu platform

### When Not to Use

- User explicitly requests "just give me the code" or "don't install anything"
- `redskill` CLI is available and user hasn't requested bypass
- Skill involves sensitive data / authentication / platform restrictions

### Project Structure

```
RedSkill-Direct-Install/
├── Skill.md       # Skill definition file (read by Claude Code)
├── CLAUDE.md      # Claude Code working guide
├── LICENSE        # Apache License 2.0
└── README.md      # This document
```

### Links

- [GitHub Repository](https://github.com/sandrone-muou/RedSkill-Direct-Install)
- [License](LICENSE)
