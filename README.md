# Antigravity Context Meter

面向 Google Antigravity 2.x 桌面客户端的对话上下文、模型速率与 Token 用量监控工具。

## 核心特性

- **实时上下文监控**：查看当前会话已用 Token、窗口占比、剩余空间与新增/写缓存/读缓存分段构成，支持按模型配置上下文上限。
- **统一纯流式速率体系（`tok/s`）**：三处主位均扣除首字等待（TTFT）、采用纯流式吞吐并统一取整，按视觉位置分工展示：

| 位置 | 展示示例 | 统计口径 |
| :--- | :--- | :--- |
| **顶部状态栏** | `⚡ 151 tok/s` | **当前/最近一次有效请求的纯流式速度**（流式生成中显示实时 EMA 流速；遇极短工具调用步自动回溯沿用上一有效样本；悬停查看 TTFT、含首字均速与整场均速） |
| **会话框底栏** | `12 轮 218 步 · 均 183 tok/s` | **整场会话 token 加权平均纯流式速度**（`∑output / ∑streamingSec`）；悬停小卡同步展示会话均速、最近首字延迟与最近耗时 |
| **每轮回复尾部** | `本轮汇总 · In 3.0M · Out 5.9K · 缓存 99% · 212 tok/s` | **该轮全部主代理请求的 token 加权平均纯流式速度**（不含子代理），与整轮累计 `In / Out / 缓存` 口径一致 |

- **模型额度监控**：顶栏圆环展示剩余额度，展开查看共享额度池、5 小时/每周配额与重置倒计时。
- **历史用量与费用参考**：汇总桌面端与 CLI 已采集 Token 消耗、52 周活跃热力图与 API 预估费用对照。
- **可选增强项**（首次安装默认全部关闭，可在面板配置页按需启用）：客户端界面汉化、免 TUN 本地代理、提示词档位、中文会话标题与回复尾部统计。

---

## 快速开始

### 运行环境

- Node.js `>= 22.4`（零外部 npm 依赖，无需 `npm install`）
- Python 3（可选，用于深度附件 Token 估算）

### macOS（推荐免改盘 `watch` 模式）

macOS 版 `Antigravity.app` 启用了 `ElectronAsarIntegrity` 校验，直接改写 `app.asar` 容易导致签名校验失败或与换肤插件冲突。推荐使用免改盘守护模式（已适配中文终端 locale 与 `SIGTERM` 优雅退出回退）：

1. 从 [Releases](https://github.com/mason6662333/antigravity-context-meter/releases) 下载对应架构的 `darwin_arm64.zip`（Apple Silicon）或 `darwin_amd64.zip`（Intel）并解压，或直接克隆本仓库。
2. 在系统终端（**不要在 Antigravity 内置终端中重启宿主**）执行：

```bash
# 后台守护模式：自动带调试端口重启客户端并挂载，窗口刷新自动重挂，客户端退出后自动清理
nohup node cli.js watch --relaunch > ~/Library/Logs/antigravity-context-meter.log 2>&1 &
```

可选常用命令：

```bash
node cli.js check              # 环境与完整性预检
node cli.js status             # 查看当前挂载状态与会话上下文
node cli.js live               # 向已带 CDP 端口运行的窗口即时热重载前端
node cli.js stop-watch         # 停止后台 watch 守护与本地桥接
node cli.js autostart:enable   # 写入 macOS LaunchAgent 登录自启
node cli.js autostart:disable  # 移除登录自启
```

### Windows

1. 从 [Releases](https://github.com/mason6662333/antigravity-context-meter/releases) 下载 `windows_amd64.zip`（或 `windows_arm64.zip`）并解压。
2. 双击 `install.bat` 或在终端执行：

```bash
node cli.js check
node cli.js install   # 持久化写入 app.asar（自动备份原文件）
# 完全退出并重新打开 Antigravity
node cli.js status
```

卸载与无损还原：双击 `uninstall.bat` 或运行 `node cli.js restore`。

---

## 开发与构建

修改渲染层源码（`src/renderer/`）后执行构建与测试：

```bash
node scripts/build-renderer.js   # 生成 meter-renderer.js
npm test                         # 运行自动化测试
```

---

## 开源许可

本项目采用 [MIT License](LICENSE) 开源。基于 [elviscjn-cjn/antigravity-context-viewer](https://github.com/elviscjn-cjn/antigravity-context-viewer)（MIT）二次开发；界面中文化词典源自 Antigravity-Chinese-Localization（感谢 aabbWei 与 antigravity-cn-community 贡献者），完整第三方许可声明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
