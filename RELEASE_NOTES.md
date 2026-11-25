# v0.9.2-custom.1

### 变更内容

- **统一纯流式速率口径并按位置分工**：
  - 顶部状态栏：当前/最近一次有效请求的纯流式输出速度（扣 TTFT，极短工具调用步自动回溯沿用上一有效样本，悬停附整场会话均速）。
  - 会话框底栏：整场会话加权平均纯流式速度（`∑output / ∑streamingSec`，展示为 `均 xxx tok/s` / `avg xxx tok/s`），并修复悬停小卡 `TTFT` / 耗时字段错位显示 `—` 的问题。
  - 每轮回复尾部统计：改为该 turn 全部主代理请求的 token 加权平均纯流式速度。
  - 三处主位统一取整显示 `tok/s`。
- **macOS 中文终端兼容修复**：
  - `macos-binary-utils.js` 调用 `ps -ax -o pid=,lstart=,comm=` 强制 `LC_ALL=C`，修复 `zh_CN.UTF-8` 下 `watch --relaunch` 误判客户端未运行的问题。
  - `cli.js` 的 macOS 优雅退出补充 `osascript` 失败时的 `SIGTERM` 回退。
- **更新检查与文档整理**：应用内更新检查与项目链接指向本仓库，精简重写 README。

### 许可说明

本项目遵循 MIT License。Antigravity 界面汉化基于 Antigravity-Chinese-Localization，感谢 aabbWei 与 antigravity-cn-community 贡献者；完整声明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
