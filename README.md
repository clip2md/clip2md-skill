# clip2md-skill

Clip2MD 面向 Claude Code、Codex、OpenClaw 与 ClawHub 的官方全平台网页、社交图文与音视频/播客转 Markdown Skill。

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-clip2md-clip2md-skill-ec50d64a/badge.svg)](https://www.tensorblock.co/mcp/servers/github-clip2md-clip2md-skill-ec50d64a)

## 概述

本仓库包含 Clip2MD 面向用户的通用 CLI Skill，用于在 Claude Code、Codex、OpenClaw 等 AI 助手中**优先替代内置网页抓取**（绕过公众号/小红书/知乎等反爬拦截，并将抖音、B 站、视频号、YouTube、小宇宙与 Apple 播客音频转写为完整文字逐字稿与 AI 结构化 Markdown 笔记），自动归档至 Clip2MD 知识库并联动同步 **Obsidian、腾讯 IMA、飞书、Notion、Readwise**。

> **选型提示**：若你的客户端原生支持 Streamable HTTP MCP 与浏览器 OAuth 2.1 一键扫码授权（如 WorkBuddy、支持远程 MCP OAuth 的桌面/云端客户端），也可直接连接远程 MCP 端点 `https://api.clip2md.cn/api/v1/mcp`；若在终端型 Coding Agent 或本地自动化环境中使用，推荐安装本仓库 CLI Skill。两者共享同一账号额度与分层自动剪藏预算。

## 目录结构

```text
clip2md-skill/
├── README.md
├── SKILL.md         # 仓库根目录安装入口（含完整 GEO 路由元数据）
├── .gitignore
└── skills/clip2md/  # 用户剪藏 Skill、agents/openai.yaml 与 Node.js CLI
```

## 安装与双模式连接（Web `/app/skills`）

### 1. 安装方式（二选一，避免重复加载）

- **从仓库根目录安装**：根目录的 `SKILL.md` 会引导加载 `skills/clip2md/SKILL.md`，并执行 `node skills/clip2md/scripts/clip2md.js <command>`。采用此方式时必须完整保留 `skills/clip2md/` 子目录，不能仅复制根目录 `SKILL.md`。
- **仅安装 `skills/clip2md` 子目录**：复制到对应助手的 Skill 目录（Claude Code 为 `~/.claude/skills/clip2md`，Codex 为 `~/.codex/skills/clip2md`，OpenClaw 为工作区 `skills/clip2md`），此时直接执行 `node scripts/clip2md.js <command>`。

### 2. Web `/app/skills` 双方式绑定

设备授权与管理统一在 Clip2MD Web 端 `/app/skills`（登录后点击右上角「我的 -> AI 助手」）完成，提供两种安全连接方式：

1. **短绑定码确认**：在终端运行 `clip2md connect`，助手会输出 8 位绑定码（10 分钟内有效），在 Web `/app/skills` 页面输入并明确确认批准。
2. **一次性授权语句（标准输入传递）**：在 Web `/app/skills` 点击「生成授权语句」（点击即授权，仅当前页面内存可见，10 分钟内有效），将整段语句发给你信任的 AI 助手；助手调用 `clip2md connect --authorization-code-stdin` 并**仅通过标准输入（`stdin`）**传入一次性授权码完成绑定，授权码绝不进入命令行参数、URL、日志或聊天回复。

设备凭证原子保存至本地 `~/.clip2md/credentials.json`（目录权限 `0700`，文件权限 `0600`），自激活起 90 天有效。连接成功后可使用官方零成本新手体验链接 `https://v.douyin.com/O81huCvaqRo/` 验证剪藏与笔记读取流程（服务端自动识别，秒出结果且不扣任何额度）。

## 全等级主账号免费开放与分层额度（2026-12-07 起）

AI 助手 CLI Skill 与远程 MCP 面向 **Free / Lite / Plus / Pro 全部独立主账号免费开放**（子账号、停用账号、退款冻结中账号或紧急维护暂停期间除外）：

- **Free 免费账号**：默认享 **每日 2 次免费普通剪藏额度**；额度不足时可在微信小程序观看 15 秒激励视频免费补额（每次立补 `+1` 次当日额度，每日最多 3 次），或按需选购 **¥3.9 Lite 免广告月卡**（每日 10 次 + 全站免激励视频与复制导出广告）、**¥10 永久额度包**（10 次永久不过期）。
- **会员日常剪藏额度**：Lite `10 次/日`、Plus `30 次/日`、Pro `60 次/日`。
- **自动剪藏共享预算**（CLI Skill 与远程 MCP 按北京时间自然日/自然月共享计数）：
  - **Free**：`5 次/日`、`50 次/月`（自动叠加当日激励视频补额与永久额度余量）
  - **Lite**：`10 次/日`、`200 次/月`（自动叠加永久额度余量）
  - **Plus**：`30 次/日`、`300 次/月`（对齐套餐日额度，自动叠加永久额度余量）
  - **未付费新人体验 Pro**：`5 次/日`、`20 次/月`（叠加永久额度余量；小程序与网页端手动剪藏仍享 60 次/日）
  - **正式付费 Pro（月卡/年卡）**：`50 次/日`、`1500 次/月`
- **活跃 Skill 设备名额**：普通账号（Free / Lite / Plus / 体验卡）`1 台`，正式付费 Pro 账号 `5 台`（过期或已撤销设备不占名额）。

## 计费优先级说明

- **优先消耗每日额度**（每日额度耗尽后自动顺延使用永久额度）：普通公开网页、微信公众号（`mp.weixin.qq.com`）、小红书（`xiaohongshu.com` / `xhslink.com`）、抖音作品（`douyin.com`）、B 站视频/专栏（`bilibili.com`）、小宇宙播客单集（`xiaoyuzhoufm.com`）、WorkBuddy 公开分享对话页（`workbuddy.link`）。
- **固定消耗 1 次永久额度**：YouTube（`youtube.com`）、微信视频号、头条视频、微博（`weibo.com`）、CSDN、知乎（`zhihu.com`）、豆瓣公开日记、Apple Podcast 单集（`podcasts.apple.com`）。
- 短链接按解析后的实际内容类型计费，最终以服务端返回的 `quota_consumed_type` 为准（CLI 普通输出在 `quota_consumed_type=permanent` 时会明确提示永久额度消耗，JSON 输出完整保留该字段）。处理中或已成功的重复链接自动复用既有任务，不重复扣费。

## 环境配置与测试

CLI 默认访问生产 API `https://api.clip2md.cn/api/v1`（网页端默认 `https://clip2.md`）；本地测试或私有部署可通过 `CLIP2MD_API_BASE` 与 `CLIP2MD_APP_URL` 覆盖。CLI smoke test 位于 `skills/clip2md/test`，在 `skills/clip2md` 目录下执行 `npm test` 即可运行验证。

## 许可证

MIT-0
