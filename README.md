# InspirAI Skill Market

A collection of AI-powered plugins for Claude Code.

## Installation

Add this marketplace to your Claude Code:

```bash
claude plugin marketplace add inspirai-store/skill-market
```

Or in Claude Code interactive mode:
```
/plugin marketplace add inspirai-store/skill-market
```

Then browse and install plugins:
```
/plugin
```

## Available Plugins

| Plugin | Description |
|--------|-------------|
| [gen](./plugins/gen-skill/) | 通用素材生成 - AI 图片/视频/音频/文本/截图，支持多 Provider |
| [apispec](./plugins/apispec-skill/) | API 规范管理工具 - 跨项目 API 文档的初始化、更新、查询与搜索 |
| [aliyun](./plugins/aliyun-skill/) | 阿里云资源管理 - ECS、OSS、DNS、RDS、ACK、ACR、SLB、AI |
| [wxm](./plugins/wxm-skill/) | 微信小程序开发调试 - 编译、截图、日志、测试与 UI 迭代 |
| [deploy](./plugins/deploy-skill/) | 智能部署 - 自动检测策略，预检查、发布、监控一体化 |
| [audit](./plugins/skill-audit/) | Skill 重叠分析 - 检测功能重复，辅助精简配置 |
| [evo](./plugins/evo-skill/) | 技能自我进化 - 检测流程问题信号，生成报告，引导改进 |
| [chplg-devtools](./plugins/chplg-devtools-skill/) | Chrome 扩展调试 - 收集日志、错误、网络请求，MCP 集成查询 |
| [web-reader](./plugins/web-reader-skill/) | 智能网页阅读器 - 抓取文章/下载视频并归档，支持微信/飞书/知乎/B站等 |
| [browser-fetch](./plugins/browser-fetch-skill/) | 指纹浏览器抓取 - Camoufox 反检测浏览器，绕过反爬保护 |
| [inspirai-mode](./plugins/inspirai-mode/) | 多 CLI 协作开发模式 - Claude Code 后端/部署 + Gemini CLI 前端，Pencil 交互稿，handoff 交接 |
| [secure-input](./plugins/secure-input/) | 本地安全输入 - 弹框接收密钥，直接投递到进程、配置或网页，AI 只接收状态 |
| [voice-studio](./plugins/voice-studio/) | 声音试听与配音 - 百炼 / MiniMax 音色筛选、A/B 比较、常用声线、缓存与音频导出 |
| [blog-publish](./plugins/blog-publish/) | 博客发布 - 多媒体准备、草稿、固定版本审核、发布与撤回，支持 Windows/macOS CLI |
| [victoria-observability](./plugins/victoria-observability/) | Victoria 只读观测 - 日志/指标关联分析、客户端初始化与 MCP 接入，支持 Codex 和 Claude Code 技能用法 |
| [apple-gift-card](./plugins/apple-gift-card-skill/) | 美区 Apple 电子礼品卡 · Amazon 下单与查单、邮件领取、访问受限排查和 App Store 兑换 |

## Install a specific plugin

```bash
claude plugin install gen@skill-market
```

## License

MIT
