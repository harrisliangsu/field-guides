# ego 无痕窗口

仅在入口授权范围内操作。网页业务仍按当次任务授权。

- 先用 `listTaskSpaces()` 检查，优先复用本会话已有的无痕 Space。`user` 或 `agentDelegatedToUser` 不等于空闲，不能仅凭网页标题判断无痕及归属。无法确认时新开，不征用其他会话的 Space。

- macOS 开启方法：激活 `ego lite` 后按 `Cmd+Shift+N`，或执行：
  ```bash
  osascript <<'APPLESCRIPT'
  tell application "ego lite" to activate
  tell application "System Events" to tell process "ego lite"
    click menu item "打开新的无痕式窗口" of menu 1 of menu bar item "文件" of menu bar 1
  end tell
  APPLESCRIPT
  ```
  若本会话的 Agent 锁使菜单未生效，可先 `handOff()` 自己的 Space 再开，不解锁其他会话。

- 开窗后确认对应的 Space ID，不盲取列表最后一项。使用 `claimTaskSpace(id)` 接管，通过 `task.tabs()` 找到标签，对未标记标签先 `task.adopt(tab.page)` 再操作。记录 Space ID；恢复本任务此前 `handOff()` 的 Space 使用 `takeOverTaskSpace(id)`。

- **任务完成后默认自动关闭本任务新建或经确认可关闭的复用窗口。** 先保存产物，再 `task.finish({ keep: [] })`。原生初始标签可能标记为 `openedBy: "unknown"` 而受到关闭保护；对确认属于本任务、可关闭且无用户新增内容的这类标签，先 `page.close()` 再 `finish()`。检查关闭回执，不关闭其他窗口或用户新增页面。用户明确要求保留，或正在等待用户登录、验证码等操作时例外使用 `handOff()`；等待不算完成。

- 同一 profile 的多个无痕窗口可能共享会话：新开不保证全新登录态，关闭单个窗口不保证清空会话。不得为清理本任务而关闭其他人的窗口或清除全局 Cookie。
