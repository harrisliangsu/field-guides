# 中国大陆使用 Gemini 完整指南（含 macOS App 两大问题根因与修复）

> 记录时间：2026-12-19
> 实测客户端：`Gemini.app` (`com.google.GeminiMacOS`) `1.159.4.1815`（macOS 原生 arm64 应用，系统代理 `127.0.0.1:7890`，规则模式，未开启 TUN）
> 说明：文中将**已通过日志/抓包/反汇编实证的结论**与**社区公开经验**明确区分；客户端版本迭代后部分内部字段可能变化，请以实测为准。

## 目录

- [一、前置设置：账号、地区、语言与网络分流](#一前置设置账号地区语言与网络分流)
- [二、macOS App 问题一：系统代理下对话报 `Gemini can’t respond`，开 TUN 才正常](#二macos-app-问题一系统代理下对话报-gemini-cant-respond开-tun-才正常)
- [三、macOS App 问题二：网页端有 `Agent`，但桌面端侧边栏缺失](#三macos-app-问题二网页端有-agent但桌面端侧边栏缺失)
- [四、常见疑问与切换网络注意点（FAQ）](#四常见疑问与切换网络注意点faq)
- [五、关键路径速查表](#五关键路径速查表)

---

## 一、前置设置：账号、地区、语言与网络分流

### 1.1 官方开放条件（含个人 Agent）

截至 2026 年 12 月中旬 Google 公开推送的消费级 **Gemini Agent**（`gemini.google.com/agent` 及桌面/移动客户端侧边栏 `Agent` 入口）门槛如下：

| 项目 | 要求 |
| --- | --- |
| 账号类型 | **个人 Google 账号**（年满 18 岁）；Workspace 企业/学校账号及受监管账号不支持消费级个人 Agent |
| 订阅要求 | 免费账号可用（付费订阅主要影响算力额度与主动提醒频率） |
| 首批开放地区与语言 | 美国（英语）、加拿大（英语/法语）、澳大利亚（英语）、韩国（韩语）；中国大陆及港澳台不在首批范围 |
| 配套开关 | 建议开启 Gemini 历史记录（Activity）与任务功能；如需跨应用协作，按需连接 Gmail / Calendar / Drive（Personal Intelligence） |

> 注：以上开放地区与语言范围会随 Google 后续扩区而变化。

### 1.2 账号、语言与系统地区检查

1. **Google 账号语言**：设为与出口地区匹配的支持语言（例如美国出口对应 `English (United States)`）。
2. **付款资料国家/地区**：打开 `https://pay.google.com` → 设置 → 查看「国家/地区」。若历史资料与当前访问地区长期不一致，可能影响部分功能可见性。（变更前请自行了解 Google 付款资料相关政策与影响。）
3. **macOS 系统地区与语言**：

   ```bash
   defaults read -g AppleLocale
   defaults read -g AppleLanguages
   ```

   如需使用美国区域环境，可在「系统设置 → 通用 → 语言与地区」中调整后重开 App。
4. **先核对网页端与桌面端是否同一个账号**：
   - 使用无痕窗口打开 `https://gemini.google.com` 与 `https://gemini.google.com/agent`。
   - 多账号用户很容易出现「浏览器登录 A 账号有 `Agent`，桌面端登录 B 账号没有」的误判，务必对照左下角头像与账号名。

### 1.3 代理与分流设置（以 Clash Party / mihomo 为例）

1. **确认 macOS 系统代理已生效**：

   ```bash
   scutil --proxy
   ```

   确认 `HTTPEnable`、`HTTPSEnable`、`SOCKSEnable` 均为 `1`，且端口指向代理客户端本地混合端口（例如 `127.0.0.1:7890`）；同时确认 `ExceptionsList` 未误包含 `*.google.com` 或 `*.googleapis.com`。

2. **规则分流建议（让核心域名走同一稳定支持地区节点）**：

   确保以下域名规则优先级靠前，并指向**同一稳定支持地区（如美/加/澳/韩）的代理分组**，避免部分请求落入直连或跨国混分流：

   ```yaml
   - DOMAIN-SUFFIX,googleapis.com,<你的支持地区代理组>
   - DOMAIN-SUFFIX,google.com,<你的支持地区代理组>
   - DOMAIN-SUFFIX,gstatic.com,<你的支持地区代理组>
   - DOMAIN-SUFFIX,googleusercontent.com,<你的支持地区代理组>
   ```

   主要覆盖的域名包括：`gemini.google.com`、`www.googleapis.com`（OAuth2）、`accounts.google.com`（Cookie 交换）、`robinfrontend-pa.googleapis.com`（桌面端对话流 gRPC）、`clients6.google.com` 等。

3. **避免 DNS 污染干扰**：
   - 若客户端未通过 HTTP/SOCKS5h 代理把域名交给代理端解析，本地直连公网 DNS 查询 Google 域名可能会拿到污染 IP。
   - 检查代理是否支持远端解析，或在排查时使用 `dig` / `scutil --dns` 核对当前系统 DNS 返回结果。

4. **多 VPN 并存时的排查提示**：
   - 若电脑同时运行其他分流 VPN，可用下面命令核对目标 Google IP 实际走哪张网卡（替换为实际解析到的 IP）：

     ```bash
     route -n get <google-ip>
     ```

   - 通常普通 Split-Tunnel VPN 不会包含 Google 网段；只有当你确认某张隧道网卡真的接管了 Google IP 或开了 Clash TUN（虚拟网卡）时，流量才会被路由层拦截。

> **常见误区**：很多人看到 Clash 规则里**明明已经有** `DOMAIN-SUFFIX,googleapis.com`，却依然在关闭 TUN 时连不上 Gemini macOS App。这通常不是缺规则，而是下面的 **问题一**。

---

## 二、macOS App 问题一：系统代理下对话报 `Gemini can’t respond`，开 TUN 才正常

### 2.1 现象

- 只开启 Clash Party 系统代理（不开启虚拟网卡 TUN）时，发消息约 15 秒后报：
  `Gemini can’t respond / Try again later.`
- 一旦开启 TUN（虚拟网卡）立刻恢复正常。
- 关闭 TUN 后，如果 Gemini 进程不退出，在约 50 分钟内仍可能正常对话；但过期或重启后立刻再次失败。
- 提示文案非常笼统，很容易误以为是账号地区被封或节点有问题。

### 2.2 根因解析

Gemini macOS App（原生 Swift/ObjC/C++）内部实际上有 **3 套彼此独立的网络栈**：

| 网络栈 | 典型用途 | 是否遵守 macOS 系统代理（`scutil --proxy`） |
| --- | --- | --- |
| `CFNetwork` / `NSURLSession` | 更新检查等请求 | **是** |
| `GRPC2`（`grpc-swift` + `NIOTS`） | 对话流 `robinfrontend-pa.googleapis.com` | **是** |
| `argo` + 内嵌 `libcurl` | OAuth2 token 刷新（`www.googleapis.com`）、登录 Cookie 交换（`accounts.google.com`） | **默认否**（受 `enable_proxy_resolver` 开关控制） |

```mermaid
flowchart TD
    A["点击发送 / Retry"] --> B["argo / libcurl 刷新 OAuth Token"]
    B --> C{"enable_proxy_resolver 是否开启?"}
    C -- "否（默认）" --> D["curl_api.cc:708\n显式传入 CURLOPT_NOPROXY = '*'"]
    D --> E["忽略系统代理与所有 PROXY 环境变量\n直连 www.googleapis.com:443"]
    E --> F{"是否有 TUN / 可直连网络?"}
    F -- "无（家庭系统代理模式）" --> G["6s 超时 (curl 28 -> 86)\n循环重试，约 15s 后报错\nGeminiAuthorizerError code=0"]
    F -- "有（TUN 拦截）" --> H["OAuth 成功 (~50m TTL)\n后续 GRPC2 走 127.0.0.1:7890"]
    C -- "是（sys_preferences.json）" --> I["ProxyResolverImpl 读取系统代理\nOAuth 与 Cookie 均走 127.0.0.1:7890"]
    I --> J["创建 GRPC2，对话正常"]
```

两个关键反汇编证据（基于 `Gemini.app` `1.159.4.1815`）：

1. **为什么设置 `HTTP_PROXY` / `HTTPS_PROXY` / `ALL_PROXY` 或 `launchctl setenv` 完全无效？**
   在 `argo/net/curl_api.cc:708` 中，当 `proxy_resolver_ == nullptr`（即 `enable_proxy_resolver=false`）时，代码会显式调用：
   ```c
   curl_easy_setopt(curl, CURLOPT_NOPROXY, "*");
   ```
   这会直接指示 `libcurl` **忽略所有大小写代理环境变量**（无论单进程 `env` 还是全局 `launchctl setenv` 都不起作用）。

2. **为什么「以前好像可以，突然某天不行」？**
   - 当网络环境允许直连 Google 或开过一次 TUN 后，`argo` 在内存中拿到 OAuth access token（有效期约 50 分钟）。
   - **只要 token 还没过期且进程没重启**，后续聊天流走的 `GRPC2` 本身遵守系统代理，所以切回只开系统代理的环境仍能短期正常使用；一旦 ~50 分钟后触发刷新且处于无法直连又没开 TUN 的网络，就会持续陷入 `curl 28 -> 86` 超时循环。

### 2.3 解决方案对比

| 方案 | 效果 | 特点与建议 |
| --- | --- | --- |
| **A. 开启 Clash Party 虚拟网卡（TUN）** | 可用 | 零文件改动，最直观；但在多 VPN 并存环境下需要留意路由冲突 |
| **B. 启用内置 `EnableProxyResolver`（推荐免 TUN）** | **实测可用** | 只需新建一个用户级 JSON 文件，**不改 `.app`、不破签名、自动更新不丢失** |
| **C. 设置 `HTTP_PROXY` / `HTTPS_PROXY` / `ALL_PROXY` 或 `launchctl setenv`** | **实测无效** | `CURLOPT_NOPROXY="*"` 会屏蔽所有代理环境变量，且全局 `launchctl setenv` 还会影响其他 GUI App |

### 2.4 方案 B 配置步骤（推荐）

在用户目录创建 `sys_preferences.json`：

```bash
mkdir -p "$HOME/Library/Application Support/com.google.GeminiMacOS"
cat <<'EOF' > "$HOME/Library/Application Support/com.google.GeminiMacOS/sys_preferences.json"
{"EnableProxyResolver": true}
EOF
chmod 644 "$HOME/Library/Application Support/com.google.GeminiMacOS/sys_preferences.json"
```

然后**完全退出并重新打开 Gemini**（`⌘Q` 后从启动台/Spotlight 正常启动，无需带任何环境变量）。

> 为什么在 `PROD` 正式版里也能生效？
> 对 `argo_lib.cc:150` 与 `config_loader.cc` 的只读分析表明：`PROD` 构建无条件加载 `sys_preferences.json`（仅 `disable_encryption` 受 `PROD` 限制）；只要 `DirectConnection` 不为 `true`，`EnableProxyResolver` 会与远程 `enable_proxy_resolver` 做 **OR** 运算，从而启用客户端自带的 `ProxyResolverImpl` 读取 macOS 系统代理。

### 2.5 实测对比数据

| 检查项 | 默认无配置（TUN 关） | 带 `HTTP_PROXY`/`HTTPS_PROXY`/`ALL_PROXY` 启动（TUN 关） | 配置 `sys_preferences.json` 干净启动（TUN 关） |
| --- | --- | --- | --- |
| `Enabling proxy resolver` | 无 | 无 | **有（`Proxy type resolved to FIXED`）** |
| `curl 28 -> 86` 超时 | 持续循环（复现窗口 `110` 次） | 持续循环（`23` 次） | **`0`** |
| `curl 35` SSL 错误 | 偶发 | `0` | **`0`** |
| 代理例外配置警告 | 无 | 无 | **`0`** |
| `lsof` 直连 Google `SYN_SENT` | `16/16` | `16/16` | **`0`** |
| `argo` / OAuth 走 `127.0.0.1:7890` | 否 | 否 | **是（OAuth、Cookie、GRPC2 全通）** |

### 2.6 验证与回滚

**只读验证最新诊断日志**（避免粘贴完整日志，以免泄露 Cookie / Token / 邮箱）：

```bash
LOG="$(ls -t "$HOME/Library/Caches/com.google.GeminiMacOS/Logs"/diagnostic*.log | head -n 1)"
grep -E "enable_proxy_resolver|Enabling proxy resolver|Proxy type resolved|Remapped curl code 28|Unsupported curl code 35|status=OK, has_token=1|Exchanged sign-in cookies|Creating new GRPC2 client|Unexpected error setting|Invalid proxy exception" "$LOG" | tail -n 30
```

预期看到：
- `enable_proxy_resolver=1`、`Enabling proxy resolver`、`Proxy type resolved to FIXED`
- `status=OK, has_token=1`、`Exchanged sign-in cookies`、`Creating new GRPC2 client`
- 没有 `Remapped curl code 28`、`Unsupported curl code 35`、`Unexpected error setting` 或 `Invalid proxy exception`

**只读检查进程 socket**（确认没有直连 Google 的 `SYN_SENT`）：

```bash
lsof -nP -i -a -p "$(pgrep -x Gemini)"
```

**回滚方式**：

```bash
rm "$HOME/Library/Application Support/com.google.GeminiMacOS/sys_preferences.json"
# 然后完全退出并重启 Gemini
```

### 2.7 关于账号风控的客观说明

配置 `sys_preferences.json` **不修改 `/Applications/Gemini.app` 二进制、不破坏代码签名、不伪造设备信息或请求头**，只是启用官方客户端内部已编译的系统代理开关。与开 TUN 相比，最终流量出口、目标域名与节点完全一致。影响账号风控的主要因素仍是**出口 IP 质量、是否频繁跨国切换节点及是否遵守服务条款**（任何方案都不能替代平台自身的风控判定）。

---

## 三、macOS App 问题二：网页端有 `Agent`，但桌面端侧边栏缺失

### 3.1 现象

- 网页端 `https://gemini.google.com/agent` 可以正常看到 `Agent`；
- 但 macOS 桌面端侧边栏没有带星形图标的 `Agent`（快捷键 `⇧⌘X`），输入框下方也没有 `Chat | Task` 切换胶囊，顶部原生菜单 `View → Switch to Task` 呈灰掉禁用状态。
- **直接退出并重开 Gemini 依然不会出现。**

### 3.2 先排除 3 个常见误区

1. **账号不同**：对照网页端和桌面端左下角的登录账号是否完全一致。
2. **入口被折叠**：检查侧边栏 `More`、输入框 `+`、模型切换菜单；若确实没有，说明总开关未下发而不是被藏起来了。
3. **代理分流或本地网络检测**：确认 Google/Gemini 相关域名已全部走同一个支持地区代理组；在 `1.159.4.1815` 二进制中**没有**本地公司 Wi-Fi / VPN 检测逻辑。

### 3.3 根因解析

1. **网页端与 macOS 桌面端使用两套独立的特性开关系统**。桌面端侧边栏的 `Agent` 入口（内部代号 `Vega`）受本地 Phenotype 总开关 **`Vega__enable_vega`（ID `45882586`）** 控制（二进制默认值为 `false`）。
2. **为什么普通退出重开还是刷不出来？**
   - `ClientFlagsServiceImpl` 在启动时只调用 `performSync(force: false)`。
   - 只要 `~/Library/Caches/PHTPhenotype/` 里**已经存在一份本地快照**，启动检查就会被 Heterodyne **节流（throttle）** 直接跳过，日志记录：
     ```text
     syncAndRefreshFlags: awaiting Heterodyne sync (force: false)
     syncAndRefreshFlags completed. Attempt made: false
     enablePeriodicPhenotypeSync is false; periodic sync stopped
     ```
   - 即使你已经切好了支持地区节点和英文环境，客户端仍会继续沿用旧缓存里缺少 `45882586` 的快照。

### 3.4 解决步骤（先备份、可完全回滚）

1. **确保前置条件就绪**：稳定连接支持地区（美/加/澳/韩）节点，确认系统与 Gemini App 语言为对应支持语言；若刚完成问题一，先确保 `sys_preferences.json` 已生效。
2. **完全退出 Gemini**：

   ```bash
   osascript -e 'tell application "Gemini" to quit'
   ```

   等待几秒确认后台主进程已退出（`pgrep -x Gemini` 无输出）。
3. **备份并移走本地 Phenotype 缓存**（不要直接 `rm`）：

   ```bash
   mv "$HOME/Library/Caches/PHTPhenotype" "$HOME/Library/Caches/PHTPhenotype.bak-$(date +%Y%m%d-%H%M%S)"
   ```

4. **重新打开 Gemini**：启动时因无本地快照，会真正向 Google 发起一次 Heterodyne 同步（实测从缺失直接拉下 `Vega__enable_vega (45882586) = True` 及相关 `AgentMode` / NUX 开关）。
5. **检查界面与日志**：
   - 界面检查：侧边栏 `New chat` 上方出现 `Agent NEW`（`⇧⌘X`），输入框下方出现 `Chat | Task` 切换胶囊，`File → Agent` 可见，`View → Switch to Task` 恢复可用。
   - 日志检查：

     ```bash
     LOG="$(ls -t "$HOME/Library/Caches/com.google.GeminiMacOS/Logs"/diagnostic*.log | head -n 1)"
     grep -E "syncAndRefreshFlags|Attempt made:|remy_onboarded" "$LOG" | tail -n 20
     ```

     首次同步应能看到 `syncAndRefreshFlags completed. Attempt made: true`。

6. **回滚方式**（如遇异常）：

   ```bash
   osascript -e 'tell application "Gemini" to quit'
   rm -rf "$HOME/Library/Caches/PHTPhenotype"
   mv "$HOME/Library/Caches/PHTPhenotype.bak-<你的备份时间戳>" "$HOME/Library/Caches/PHTPhenotype"
   ```

> 提示：**不要只手改 `~/Library/Preferences/com.google.GeminiMacOS.plist` 里的 `user1_enableVega`**，它只是远程同步下来的镜像缓存，无法替代真正的服务端同步。

### 3.5 社区公开经验补充（非官方承诺，仅供参考）

除上述桌面端强刷 Phenotype 缓存的方法外，2026 年 12 月公开社区（X）上多位用户还反馈了以下经验：

- **桌面端切换语言触发**：部分中文界面用户反馈在 `Settings → General → Language` 中切到 `English` 后约 10 秒出现 `Agent`，切回中文后仍保留（若你的桌面端本来就是英文，此操作通常不如强刷 `PHTPhenotype` 缓存直接）。
- **先在网页版完成初始化**：部分非首发地区用户反馈先在支持地区节点下用无痕窗口打开 `gemini.google.com/agent`，点击开始并对话几句后，再回 App 切换对应语言或登出重登可触发入口。

---

## 四、常见疑问与切换网络注意点（FAQ）

1. **App 自动更新后 `sys_preferences.json` 会失效吗？**
   - 不会。它位于 `~/Library/Application Support/com.google.GeminiMacOS/`，在 `/Applications/Gemini.app` 外部，覆盖更新不会删除。只有 Google 未来移除或重命名 `EnableProxyResolver` 字段时才会失效（或若官方后续默认开启 `enable_proxy_resolver`，就不再需要它）。

2. **不同网络之间切换（例如外网 / 家庭 / 多 VPN 环境）还会复发吗？**
   - **对话失败**：只要系统代理配置正常（若关闭代理软件则确保 `scutil --proxy` 也同步关闭，避免指向已关闭的本地端口），`sys_preferences.json` 会跟随系统代理工作。若合盖唤醒或切换网络后偶发连接缓存卡住，退出重开一次 Gemini 即可。
   - **`Agent` 菜单**：短时间内不会频繁消失（节流期间沿用已同步的快照）。但下次节流到期重新同步时，如果当时刚好连在**不支持地区节点或直连出口**，服务端有可能重新下发不包含 `Vega__enable_vega` 的快照。保持支持地区节点即可；万一再消失，按第三节备份移走 `PHTPhenotype` 重拉即可。

3. **备份目录 `PHTPhenotype.bak-*` 要一直留着吗？**
   - 用稳几天确认无异常后，可以自行删除备份目录。

4. **对外求助或贴日志时需要注意什么？**
   - Gemini 的诊断日志和 `PHTPhenotype` 缓存中可能关联账号 ID、邮箱、会话标题或脱敏前信息。向他人分享日志前务必检查并脱敏，不要直接上传原始缓存或截图。

---

## 五、关键路径速查表

| 路径 | 用途 | 是否在 `.app` 外（更新保留） |
| --- | --- | --- |
| `~/Library/Application Support/com.google.GeminiMacOS/sys_preferences.json` | 启用内置 `EnableProxyResolver` | 是 |
| `~/Library/Caches/com.google.GeminiMacOS/Logs/diagnostic*.log` | 运行诊断日志（查 `Enabling proxy resolver`、`curl 28 -> 86`、`Attempt made`） | 是 |
| `~/Library/Caches/PHTPhenotype/` | Phenotype 特性开关缓存与节流元数据 | 是 |
| `~/Library/Preferences/com.google.GeminiMacOS.plist` | 用户偏好与 flag 镜像（排查参考，不建议手改） | 是 |
