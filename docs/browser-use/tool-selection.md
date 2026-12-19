# Browser Use 工具选型指南

给 AI 编程 Agent（如 Codex、Claude Code、Cursor、Antigravity 等）接入浏览器操作能力时，不同工具面向的是完全不同的场景。本篇对比目前常见的 4 类主选方案及原生桌面 GUI 自动化的边界，给出直接可用的选型建议。

## 一、核心对比总表

| 工具 | 架构与控制模型 | 支持浏览器 | 登录态复用 | 核心强项 | 主要局限 |
| --- | --- | --- | --- | --- | --- |
| **`ego-lite` / `ego-browser`** | 人机协同 Chromium 桌面浏览器 + 本地 Node.js / CDP 脚本化 Skill | Chromium（`ego-lite` 自身） | **强**（可导入现有 Chrome 登录态与 Cookie，与人共用浏览器、隔离 Task Space） | 无需反复过登录墙/2FA、独立标签空间不抢焦点、单轮脚本批处理省轮次与 token | 绑定 `ego-lite` 桌面客户端，不覆盖 Firefox/WebKit |
| **`playwright-mcp`**（Microsoft） | MCP Server（基于 Playwright），由宿主 Agent 逐步调用工具 | Chrome / Edge / Firefox / WebKit (Safari) | 需自行挂载持久 profile 或脚本登录（默认常为空白隔离环境） | 跨浏览器引擎、无障碍树快照 + 元素 ref 稳定、适合 UI 流程验收与回归测试 | 工具本身无自主循环，依赖宿主 Agent 决定每一步；长流程轮次较多 |
| **`chrome-devtools-mcp`**（Google） | MCP Server（基于 Puppeteer / CDP），由宿主 Agent 逐步调用 | Chrome / Chrome for Testing | 视启动参数而定 | 深度诊断前端性能 trace、Lighthouse、堆内存快照、网络请求体与控制台报错 | 仅支持 Chrome；偏诊断排查而非通用业务流程驱动 |
| **`browser-use`** | 独立自主 Agent 框架（Python 为主），内置 LLM + 视觉/DOM 循环 | Chromium / Chrome（本地或云端浏览器） | 需自行配置持久会话或云端基础设施 | 一句话自然语言驱动开放式端到端任务，适合独立脚本跑采集与多页探索 | 自带每步 LLM 推理循环，DOM 复杂时 token 消耗高，可能陷入动作死循环 |

> **与原生桌面 GUI 自动化的边界**：如果你的目标是操作 **macOS / Windows 原生桌面 App**（而非网页），应改用系统无障碍树驱动的 GUI 工具（如 `cua-driver`），不要硬塞进 browser-use 工具里。

## 二、各可选项详解

### 1. `ego-lite` / `ego-browser`（推荐作为日常协作默认选项）

- **定位**：专为“人类与 AI 共用同一浏览器”打造的 Chromium 桌面客户端，配套 `ego-browser` Skill。
- **特点**：
  - 首次使用可导入 Chrome 配置（Cookie、历史、书签、扩展），直接操作已登录网站，减少反复登录和验证码阻断。
  - 通过 **Task Space** 隔离 Agent 任务与用户标签页，不抢窗口焦点；遇到需要人工接管的步骤可随时切过去处理，完成后再交回。
  - 由 Agent 一次性提交一段 JavaScript（Node.js + CDP）完成多步操作与等待，比“一步一调”更省往返和 token。
- **适合**：日常与 coding agent 协作操作已登录后台/SaaS 网页、表单填写、页面信息提取、视觉与交互验收。
- **不适合**：需要覆盖 Firefox / Safari WebKit 兼容性测试，或 CI 无头跨浏览器回归。

### 2. `playwright-mcp`

- **定位**：微软官方提供的 Playwright MCP 服务，把浏览器操作原语暴露给支持 MCP 的客户端。
- **特点**：
  - 覆盖 Chrome / Edge / Firefox / WebKit 四类引擎，交互模型成熟稳定。
  - 基于无障碍树快照（accessibility snapshot）和元素引用定位，比纯截图点击更省 token、确定性更高。
- **适合**：在 IDE/coding agent 里编写和调试端到端测试、多浏览器兼容性验收、需要严格逐步可控的网页流程验证。
- **不适合**：需要开箱即用复用日常浏览器全部登录态，或希望一次脚本运行完成大量无分支动作的场景。

### 3. `chrome-devtools-mcp`

- **定位**：Google Chrome DevTools 团队提供的 CDP 诊断型 MCP 服务。
- **特点**：
  - 核心价值在于**诊断**而非“点点点”：性能 trace、Core Web Vitals / Lighthouse 审计、内存堆快照对比、完整网络请求/响应头及控制台错误分析。
- **适合**：排查页面加载慢、卡顿、内存泄漏、布局偏移、复杂网络报错等前端工程问题。
- **不适合**：替代 Playwright 做跨浏览器流程驱动，或长期驱动日常业务网站。

### 4. `browser-use`

- **定位**：开源 Python 自主浏览器 Agent 框架（也提供云端浏览器基础设施）。
- **特点**：
  - 与两个 MCP 服务不同，它不是“被动工具”，而是自己维护每一步“观察 → 思考 → 动作 → 恢复”的 Agent 循环。
  - 适合把一个开放目标直接丢给独立后台脚本自主探索执行。
- **适合**：独立 Python 服务/自动化脚本、跨多页面的开放式信息整理与研究任务。
- **不适合**：已经处在 Claude Code / Codex / Cursor 等强 Agent 对话里、追求低成本高确定性的日常调试或验收（会形成“Agent 套 Agent”，token 开销高且可控性变差）。

## 三、场景决策速查

| 你的需求 | 优先选择 | 备选 |
| --- | --- | --- |
| 日常操作**已登录**网页（后台、文档、SaaS、社媒） | `ego-browser`（`ego-lite`） | `playwright-mcp`（配持久 profile） |
| 开发时做 UI 交互验证、写 E2E 测试、测多浏览器 | `playwright-mcp` | `ego-browser`（仅 Chromium 验收） |
| 排查页面性能、内存泄漏、Lighthouse、网络请求细节 | `chrome-devtools-mcp` | 配合 `playwright-mcp` 复现 |
| 独立 Python 脚本跑开放式长任务（无宿主 Agent） | `browser-use` | Playwright 原生脚本 |
| 操作非浏览器的原生桌面 App（设置、客户端窗口等） | 系统无障碍驱动（如 `cua-driver`） | — |

### 常见实用组合

- **日常开发组合**：默认用 `ego-browser` 处理已登录页面与快速验收；涉及跨浏览器回归用 `playwright-mcp`；遇到性能/控制台疑难杂症时切 `chrome-devtools-mcp`。
- **纯查询优先 API**：能通过官方 CLI 或只读 API 直接拿到的数据，不必绕浏览器 UI。

## 四、通用隔离与安全实践

无论选哪一种工具，建议遵守以下原则：

1. **会话隔离**：为每个任务使用独立的 Space / 标签组或 BrowserContext，不误关或误操作用户正在使用的页面。
2. **禁止全局清状态**：排查单站问题时不要随手清除整个浏览器的 Cookie 或存储。
3. **人工接管边界**：遇到登录凭据、二次验证、付款确认或人机验证（CAPTCHA）时交由人工完成，不要尝试绕过或硬猜凭据。
4. **生命周期收尾**：任务完成后交付结果并关闭本任务新建的临时页面；仅在用户明确要求保留或正在等待人工操作时保留页面。
5. **经验沉淀卫生**：不要在规则文件或笔记里保存 Cookie、Token、动态页面元素 `ref` 或过期授权。

## 五、附录：`ego-browser` 无痕窗口操作要点（macOS）

- 先调用 `listTaskSpaces()` 检查，优先复用本会话已有的无痕 Space；不能仅凭标题、`user` 或 `agentDelegatedToUser` 判定空闲，无法确认时新开，不征用其他会话的 Space。
- macOS 开启新无痕窗口：激活 `ego lite` 后按 `Cmd+Shift+N`，或通过菜单栏 AppleScript 打开：

  ```bash
  osascript <<'APPLESCRIPT'
  tell application "ego lite" to activate
  tell application "System Events" to tell process "ego lite"
    click menu item "打开新的无痕式窗口" of menu 1 of menu bar item "文件" of menu bar 1
  end tell
  APPLESCRIPT
  ```

  若本会话的 Agent 锁导致菜单未生效，可先 `handOff()` 自己的 Space 再开，不解锁其他会话。
- 开窗后核对并记录新 Space ID（不要盲取列表最后一项）：用 `claimTaskSpace(id)` 接管，通过 `task.tabs()` 定位标签，对未标记标签先 `task.adopt(tab.page)` 再操作；恢复此前 `handOff()` 的 Space 用 `takeOverTaskSpace(id)`。
- 任务完成后先保存产物，再 `task.finish({ keep: [] })` 关闭本任务窗口。原生初始标签可能标为 `openedBy: "unknown"` 受保护；确认属于本任务且无用户新增内容时，先 `page.close()` 再 `finish()`，并核对关闭回执。等待登录或验证码时使用 `handOff()`（等待不算完成）。
- 同一 profile 的多个无痕窗口可能共享会话：新开不保证全新登录态，关闭单个窗口不保证清空会话；不要通过关闭他人窗口或清除全局 Cookie 来清理状态。
