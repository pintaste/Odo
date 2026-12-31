# Odo

[English](README.md) | 简体中文

Odo 是一个原生 macOS 14+ 菜单栏应用，随包附带命令行工具 `odo-cli`，用来统一查看 AI 编程工具的订阅额度、统计本机 Token 消耗，并在不同编程 Agent 之间接力会话。整个项目用纯 Swift（`AppKit` 和 `SwiftUI`）编写，不套 Electron，也不依赖外部 `agyx` 或 `ccx` 可执行文件。

![Odo 订阅配额看板](docs/screenshots/zh/quotas-light.png)

## 安装

前往 [GitHub Releases](https://github.com/pintaste/Odo/releases/latest) 下载最新版的 `Odo-v*-macOS-arm64.zip`，解压后将 `Odo.app` 移入 `/Applications` 或 `~/Applications` 即可运行。

```bash
open ~/Applications/Odo.app
```

发布包目前针对 Apple Silicon 与 macOS 14 及以上版本做了 ad-hoc 签名。如果首次打开遇到系统拦截，清除隔离属性后再启动：

```bash
xattr -dr com.apple.quarantine ~/Applications/Odo.app
open ~/Applications/Odo.app
```

从 `v1.2.0` 起，Odo 内置了纯 Swift 应用内自更新（入口位于「设置 → 关于」与菜单栏右键「检查更新…」），通过 Ed25519 签名与 SHA-256 双重校验、APFS 原地原子替换（`renameatx_np`），更新期间不会中断正在运行的 `odo-cli mcp` 会话，并支持可选的 HTTPS GitHub 加速镜像。检查更新时通过 `odo.pinw.ca` 中转已签名的更新描述符（异常自动回退直连 GitHub），仅附带应用版本与 macOS 版本用于每日轮换盐的匿名活跃计数，不上传任何账号、用量或持久设备标识；关闭自动检查更新即完全离线。

## 菜单栏、弹窗与外观工作台

点击菜单栏图标会展开宽 `316pt` 的紧凑面板（支持标签分页与平铺展开两种布局），支持一键复制完整不裁切的 2× Retina 分享截图到剪贴板（自动隐藏账号标识），也可固定为跨空间无边框可拖动的桌面悬浮面板。在「设置 → 菜单栏」或右键「显示」子菜单里，可以通过三槽位自由组合菜单栏外观（**品牌**：无 / 图标 / 缩写，**状态指示**：无 / 双条 / 竖条 / 环形 / 电量格，**文字**：无 / 百分比 / 双行），搭配胶囊外框、仅显示最紧缺项、彩色/系统单色、剩余%/已用%、4 档菜单栏字号（紧凑 / 标准 / 偏大 / 系统原大）、6 套快捷搭配，以及最多 6 个置顶服务商的拖拽排序。

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/zh/popover-light.png" width="320" alt="Odo 菜单栏弹窗（液态玻璃浅色）" /></td>
    <td align="center"><img src="docs/screenshots/zh/popover-dark.png" width="320" alt="Odo 菜单栏弹窗（液态玻璃深色）" /></td>
  </tr>
</table>

应用内置 **11 套主题**（5 浅 6 深，包含适配 macOS 26/27 的**液态玻璃 / 磨砂玻璃**三档通透度、自动模式独立浅/深槽位、Solarized、Nord、Catppuccin、纯黑与单色卡片模式）、**12 档强调色**、**6 套内置字体**（`系统默认 SF Pro`、`圆润柔和 SF Rounded`、`人文衬线 New York`、`现代几何 Avenir Next`、随包内嵌 OFL 字体 `JetBrains Mono` 与 `Odo WenKai`），以及 **3 档界面字号**（紧凑 / 标准 / 舒适）。非模态三步式**外观引导工作台**支持实时 1:1 预览主题、字体字号与菜单栏排版，确认后再写入配置。界面支持中英文实时切换，无需重启。

![Odo 外观引导工作台](docs/screenshots/zh/onboarding-dark.png)

## 订阅配额与 29 种服务商预设

Odo 原生监控 **Claude**、**ChatGPT / Codex**（按 `windowDurationMins` 优先识别 5h 与 7d 窗口）和 **Antigravity** 的 5 小时与 7 天滚动窗口、重置倒计时与消耗节奏，在主窗口中以列对齐的**配额看板**展示，点击任意行可原地展开明细；临近限额时在右上角以堆叠通知卡片提醒，悬停自动展开并支持一键会话接力。

针对 Antigravity，应用内置了多账号池，支持浏览器 Google PKCE 登录和钥匙串槽位一键切换。后台守卫通过 POSIX `stat()` 监听 `login.keychain-db` 变化，空闲时不拉起子进程；写入钥匙串时通过 `/usr/bin/security -i` 的标准输入传递令牌，避免凭据出现在进程参数里。

除了三个原生 Agent 与本地 `~/.config/magpie/quotas.json` 被动同步外，Odo 还内置了 **29 种服务商预设**：

- **浏览器 OAuth 或设备码登录（5）**：ChatGPT / Codex、Claude、GitHub Copilot（含企业版 GHE）、Grok（支持 xAI 设备码 OAuth 与本机 `~/.grok` CLI 自动识别）和 OpenRouter。
- **带滚动周期窗口的套餐（13）**：Kimi Code、智谱 GLM、Z.ai、MiniMax、火山方舟 Ark（HMAC-SHA256）、腾讯云 Token Plan（TC3-HMAC-SHA256）、阿里云百炼（ACS3-HMAC-SHA256）、小米 MiMo、Mistral Vibe、Ollama Cloud、OpenCode Go、ClinePass 和 Command Code。
- **按量余额、中转面板与自定义接口（11）**：DeepSeek、Moonshot、阶跃星辰 StepFun、硅基流动 SiliconFlow、Vercel AI Gateway、魔搭 ModelScope（魔粒）、AiHubMix、New-API / One-API、Sub2API、OpenAI 账单接口，以及兼容 `balancePath` 表达式的自定义 HTTP 接口。

暂时不看的服务商可以折叠进底部的已隐藏分组，需要时随时恢复，不会删除已保存的配置。所有 API 密钥和 OAuth 令牌均保存在 macOS 钥匙串（`com.odo.app.providerKey`）中，并由苹果签名的 `/usr/bin/security` 引擎托管且自动完成一次性旧 ACL 迁移，避免 ad-hoc 版本更新后反复弹出钥匙串授权框。

![Odo 添加服务商目录](docs/screenshots/zh/providers-dark.png)

## 本机 Token 消耗账本

Odo 直接扫描硬盘上的本地 JSONL 日志，不上传任何数据：

- Claude Code：扫描 `~/.claude/projects`，按 `message.id` 去重，并跳过标记为 `ccxImported: true` 的导入记录。
- Codex：扫描 `~/.codex/sessions` 下的 `.jsonl` 与 `.jsonl.zst`（按压缩体积动态预留 20s–240s 解压超时），对 `total_token_usage` 计算单调增量。
- Antigravity：扫描 `~/.gemini/antigravity/brain`，按 `step_index` 去重，将未命中输入与缓存读取分开记账，并以只读方式查询 `conversation_summaries.db` 还原所属项目。

增量索引以带 64 位 FNV-1a 校验的二进制 v5 格式缓存在本地。用量面板支持按今天、7 天、30 天和全部时间查看曲线与 53 周热力图，新增按模型展开的**思考深度（Thinking Level / Reasoning Effort）**明细与保留次版本号的模型计费目录（覆盖 Claude 3.x–6.x、GPT-5.x/6.x、Gemini 2.5–4、Grok），并支持点选任意一天展开当日明细、仅看云端计费模型以及美元/人民币切换。

![Odo 用量面板与 53 周热力图](docs/screenshots/zh/usage-dark.png)

## 跨端会话接力

某个订阅额度快用完时，可以直接在接力页面或右上角提醒卡片里把当前会话转交给 Claude Code、Codex 或 Antigravity 继续。

![Odo 跨端会话接力](docs/screenshots/zh/relay-light.png)

关联关系以 POSIX `flock` 文件锁（`sync.lock`）写入 `~/.ccx/pairs.json`，自动维护多端传递关联，并在取消关联时级联清理失效的间接边。遇到较长会话时，会在转交前对比完整导入与新开压缩对话的 Token 成本。

应用包内自带原生命令行工具 `Odo.app/Contents/MacOS/odo-cli`：

```bash
odo-cli hook [--antigravity]                       # 在 Agent Hook 中拉取对端未同步的新进展
odo-cli mcp --host <claude|codex|antigravity>      # 启动 stdio JSON-RPC 2.0 MCP 服务（提供 5 个接力工具）
odo-cli agy <ls|usage|use|add|import|alias|rm>     # 在终端查看额度与管理 Antigravity 多账号
odo-cli plugins status                             # 检查 Claude、Codex、Antigravity 的 Hook 安装状态
odo-cli update <check|download|install|status>     # 在终端检查、校验或安装已签名的 Odo.app 更新
```

## 反馈与支持

本仓库用于托管 Odo 的官方正式发布包、产品文档与问题反馈。如遇到问题或有功能建议，欢迎提交 [Issue](https://github.com/pintaste/Odo/issues)。

## 致谢

Odo 的全部代码使用 Swift 独立编写，部分界面思路、内嵌字体与本地文件格式兼容参考或使用了以下开源项目：

- [agyx](https://github.com/missuo/agyx)：Antigravity 多账号钥匙串槽位与 `~/.config/agyx/accounts.json` 格式兼容
- [ccx](https://github.com/AaronWong1999/ccx)：跨端会话接力思路与 `~/.ccx/pairs.json`、`sync.lock` 协议兼容
- [magpie](https://github.com/yetone/magpie)：`~/.config/magpie/quotas.json` 同步、`balancePath` 表达式语法及各家服务商额度接口参考
- [Clocker](https://github.com/n0shake/clocker) 与 [Stocker](https://github.com/pintaste/Stocker)：菜单栏与紧凑看板界面布局参考
- [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono) 与 [霞鹜文楷 LXGW WenKai](https://github.com/lxgw/LxgwWenKai) / [Klee](https://github.com/fontworks-fonts/Klee)（按 SIL OFL 1.1 协议子集化并重命名为 `Odo WenKai`，详见 [`OFL-Licenses.txt`](OFL-Licenses.txt)）
