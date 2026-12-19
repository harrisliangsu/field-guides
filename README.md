# field-guides

个人沉淀的实用技术配置、故障排查与工具使用指南仓库。每篇指南尽量基于真实复现与可验证证据整理，并附带检查命令与回滚步骤。

## 这个仓库放什么

- **系统与客户端配置**：macOS、桌面应用、代理与环境调优
- **AI 工具实战**：各类 AI 应用与工作流的配置、排障与最佳实践
- **网络与开发排障**：从现象定位到根因验证的完整排查路径

> 本仓库保持通用结构，按主题持续补充，不绑定单一产品或平台。

## 内容地图

```text
field-guides/
├── README.md                                  # 整体介绍与内容地图（当前页）
├── LICENSE                                    # MIT 协议
├── .gitignore
└── docs/
    ├── agents/
    │   └── global-agents-md.md                # 通用 AI 编程 Agent 全局约定模板（AGENTS.md）
    ├── browser-use/
    │   └── tool-selection.md                  # Browser Use 工具选型指南
    └── gemini/
        └── mainland-china-and-macos-guide.md  # 中国大陆使用 Gemini 完整指南（含 macOS App 两大问题）
```

### 按主题索引

| 分类 | 主题 | 文档 | 状态 | 说明 |
| --- | --- | --- | --- | --- |
| AI 工具与客户端 | Agent 全局规范 | [通用 AI 编程 Agent 全局约定模板（`AGENTS.md`）](./docs/agents/global-agents-md.md) | 已发布 | 适用于 Codex / Claude Code / Gemini / Antigravity 的通用协作、取证、验证与量化规范 |
| AI 工具与客户端 | Browser Use | [Browser Use 工具选型指南](./docs/browser-use/tool-selection.md) | 已发布 | 对比 `ego-browser`、`playwright-mcp`、`chrome-devtools-mcp`、`browser-use` 及原生 GUI 自动化的场景选型与实践 |
| AI 工具与客户端 | Gemini | [中国大陆使用 Gemini 完整指南（含 macOS App 两大问题）](./docs/gemini/mainland-china-and-macos-guide.md) | 已发布 | 账号/地区/语言/分流设置、免 TUN 修复 `Gemini can’t respond`、恢复 `Agent` / `Task` 菜单 |
| 网络与代理 | — | 待补充 | 规划中 | 代理分流、DNS、多 VPN 共存排障等 |
| macOS 与系统环境 | — | 待补充 | 规划中 | 桌面环境、启动项、权限与调试工具等 |
| 开发工作流 | — | 待补充 | 规划中 | CLI、自动化与日常效率工具配置等 |

## 编写与发布约定

新增一篇教程时，建议按以下方式组织：

1. 在 `docs/<topic>/` 下新建具名文档（如 `docs/<topic>/<guide-name>.md`），不要把单篇长教程直接塞进仓库根 `README.md`。
2. 写清前提条件、适用版本与验证环境，明确区分**已实证结论**、**社区公开经验**与**未验证假设**。
3. 涉及本地文件、缓存或配置修改的步骤，统一附带**备份、只读验证与回滚命令**。
4. 在本页「内容地图」和「按主题索引」中登记新条目。
5. **公网脱敏底线（必检）**：
   - 正文、代码、命令、截图和日志中不得包含任何公司信息、内网域名/IP、内部工具或账号凭据。
   - 路径统一使用 `~/` 或 `$HOME/` 泛化，不留本机用户名与个人邮箱。
   - 提交前确认仓库本地 Git 身份为个人公网身份（推荐使用 GitHub `noreply` 邮箱），避免带出工作邮箱。

## 免责声明

本仓库内容仅用于个人学习、正当工具配置与技术排障参考。请遵守相关平台的服务条款与当地法律法规。

## License

[MIT](./LICENSE)
