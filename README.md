<div align="center">
  <img src="assets/logo.svg" width="96" height="96" alt="agy-enhance-suite logo" />
  <h1>agy-enhance-suite</h1>
  <p><strong>AGY 全能增强整合包：船板液态玻璃动态壁纸 × 推理等级滑块 × 产出文件右键直达 × 官方真实额度同步 & 60fps 猫娘桌宠，零改内核一键部署</strong></p>
  <p>
    为 Google Antigravity 桌面版一站式整合「船板暖纸/暖炭排版与 1,940 条汉化」、「Steam Wallpaper Engine 动态壁纸 + iOS 书卷液态毛玻璃」、「模型菜单推理等级滑块」、「产出文件右键外部打开文件夹」与「官方 Sidecar 真实 5h/周额度自动同步 + Windows 60fps 猫娘桌宠」，全部走非侵入扩展接口，零改官方二进制。
  </p>
</div>

---

## ✨ 核心特性

- **🧩 合规无损一体集成**：安装器自动检测并按需拉取部署官方 [chuanban-antigravity-theme-patch](https://github.com/Anarcadia/chuanban-antigravity-theme-patch)，再通过其 `user/custom.css` 与 `user/custom.js` 热重载层注入动态壁纸、液态玻璃、推理滑块与文件右键增强，**零修改船板 `core/` 内核与官方二进制**。
- **🌊 书卷液态毛玻璃**：自动匹配船板全套昼夜预设（白天高对比暖白 / 净白 / 复古羊皮纸；黑夜 Claude 暖纸深夜 / 官方冷碳黑），切换 **☀️ / 📖 / 🌙** 时玻璃色调 0ms 同步切换，同时为代码块、终端与编辑器保留高可读实底。
- **🎬 全壁纸格式与三级无感降级**：
  - **Scene 场景壁纸**：内置开源引擎 `webwallgl` 通过同源 `srcdoc` + `Blob URL` 突破 HTTPS 主窗口混合内容限制，实时渲染粒子、骨骼与动画；若遇复杂工坊着色器受限或加载超时，自动按 **「WebGL 实时渲染 → 内嵌 MP4 视频 → 高清工程预览图」** 无缝降级。
  - **Video 视频 / Web 网页 / 图片项目**：原生支持 HTTP `206` Range 分片视频流、沙箱网页壁纸（自动注入 WE API shim 与默认属性）、本机图片/视频上传与定时轮播。
- **🎚️ 模型菜单推理等级滑块（兼容船板汉化）**：在输入框下方的模型选择菜单底部挂载动态星尘/点阵推理等级滑块，支持主模型列表与 `Orchestrator` 规划器档位联动及独立记忆；内置中英文等价防闪烁与 `!important` 亮色穿透机制，避免与船板汉化及菜单全局配色冲突，并可在设置面板中一键开关。
- **📂 产出文件右键外部打开文件夹**：在聊天回复或文件列表中对 AI 产出的文件链接、`data-uri` / `data-path` 胶囊或本地绝对路径右键，弹出自适应昼夜毛玻璃菜单，一键实现 **「在文件夹中显示（高亮定位文件）」「用系统默认程序打开」「复制完整路径」**；按住 `Shift + 右键` 可随时切回原生菜单，同样支持在设置面板一键开关。
- **🎛️ 原生双入口控制 & 零 Token 开销**：
  - 入口一：原生嵌入 **「系统设置 → 本地扩展 → 动态壁纸」**（与船板「Token 统计」并列），含搜索筛选、壁纸缩略图库、4 套液态玻璃预设、4 根实时滑块以及各功能开关。
  - 入口二：窗口顶部**原创猫娘拉绳挂件**（`assets/rope-gemini.png`，仿 `dsh-wallpaper-engine` 拉绳手感——按住可沿顶部自由左右拖动并记忆位置，向下拉绳 Q 弹回弹打开控制台，轻点同样可打开，右键随机换壁纸，支持在控制台隐藏）。
  - 全部设置与媒体由纯本地 `127.0.0.1:48791` 守护进程托管，日常对话 **0 额外 Token 消耗**；注册为 Antigravity 原生插件后，也支持随时用自然语言让 AI 帮你换壁纸、调参数。
- **🔋 智能省电与避让**：窗口最小化、失焦（可配置）或打开 Antigravity 内置浏览器打孔时自动暂停渲染与视频解码并让出透明视野。
- **🐱 猫娘额度桌宠增强套装（按需拉取 + 自造官方真实同步桥 & 60fps 窗口跟手）**：
  - 执行 `node install.mjs quota-pet` 或 `install --with-quota-pet` 时按需拉取 [Antigravity-Gemini-Quota-Pet](https://github.com/fornemadepi/Antigravity-Gemini-Quota-Pet)（不夹带上游受限立绘），并**自动打入本仓库自研的两项关键补丁**：
    1. **官方 Sidecar 真实额度自动同步桥（`plugins/agy-quota-pet-bridge`）**：通过 Antigravity 官方 Plugin Sidecar 接口每 45 秒直读真实 5 小时 / 每周剩余百分比与官方重置时间，自动写入 `~/.gemini/antigravity-pet-quota.json`；`quota-engine.js` 直信官方数据，彻底告别本地公式瞎估与手动重置；
    2. **Windows 60fps 原生窗口跟手补丁（`addons/quota-pet/win-follow.ps1`）**：通过 `SetWinEventHook` + `GWLP_HWNDPARENT` 绑定 Antigravity 主窗口，实现 60fps 贴靠右下角拖动、随主窗口一起最小化/还原、切到其他软件自动让位；点击「重置到屏幕右下角」或拖走时自动解绑 `Owner` 留在桌面右下角。

---

## 🏗️ 工作架构

```mermaid
flowchart LR
    WE["本机 Steam Wallpaper Engine\n(工坊 431960 / 默认项目 / 本地上传)"] --> Daemon["本地 HTTP 守护进程\n127.0.0.1:48791 (Zero-Token)"]
    Daemon -->|Blob URL + httpSource| WebWallGL["同源 srcdoc iframe\nWebWallGL 3.0 实时渲染"]
    Daemon -->|206 Range / 沙箱 HTML| Media["视频直出 / Web shim / 降级兜底"]
    Daemon -->|POST /api/reveal| Explorer["系统资源管理器\n外部打开 / 定位文件夹"]
    Chuanban["船板主题补丁 (core/)"] -->|2.5s 热重载 user/| Bridge["AGY 美化整合层\ncustom.css + custom.js"]
    WebWallGL --> Bridge
    Media --> Bridge
    Effort["推理等级滑块\neffort-slider.js"] --> Bridge
    FCM["文件右键直达菜单\nfile-context-menu.js"] --> Bridge
    FCM --> Daemon
    Bridge --> UI["Antigravity 主窗口\n液态玻璃 + 推理滑块 + 文件右键 + 控制台"]
    Sidecar["官方真实额度 Sidecar\nagy-quota-pet-bridge"] -->|45s 直读真实 5h/周额度| PetFile["~/.gemini/antigravity-pet-quota.json"]
    PetFile --> Pet["猫娘额度桌宠\n60fps Win32 跟手 + 免校准"]
```

---

## 🚀 一键全套安装

前置环境：**Node.js >= 22.0.0**（推荐 >= 22.13.0 以完整开启船板实时指标与 Token 统计）+ **Git**。

### 方式 A：终端一条命令全套自动安装（推荐）

```bash
git clone https://github.com/3269890146/agy-enhance-suite.git
cd agy-enhance-suite
node install.mjs install
```

运行 `node install.mjs install` 将自动依次完成：
1. 安装 `webwallgl` 引擎依赖；
2. 检测本机是否已装船板主题补丁，未装时自动拉取官方最新版并完成部署；
3. 备份原 `user/` 配置并将书卷液态玻璃、推理等级滑块与文件右键直达模块写入船板扩展钩子；
4. 安装 Antigravity 原生插件清单至 `~/.gemini/config/plugins/agy-wallpaper-engine/`；
5. 注册后台守护自启服务（Windows 计划任务 / macOS LaunchAgent / Linux systemd）并立即启动。

> ✨ 如需一并装上**猫娘额度桌宠**，安装时加上 `--with-quota-pet` 参数即可：`node install.mjs install --with-quota-pet`（也可后续随时运行 `node install.mjs quota-pet` 单独拉取启动）。

> 💡 若你已在 Antigravity 内部会话中执行安装，且本机 Antigravity 未带 `--remote-debugging-port=0` 启动，请在安装结束后**手动退出并重开一次 Antigravity** 即可生效（之后日常使用都会无感自动注入）。

### 方式 B：直接发给 AI Agent 自动部署

> **💬 复制发给 Antigravity / Claude Code / Codex**：  
> 请帮我克隆 `https://github.com/3269890146/agy-enhance-suite.git` 到本地工作区，检查当前 Node.js 版本（>= 22），然后运行 `node install.mjs install` 一键完成船板主题补丁、Wallpaper Engine 书卷液态玻璃、推理等级滑块及产出文件右键直达插件的全套部署（如需连带安装猫娘桌宠与官方真实额度同步桥可加 `--with-quota-pet`）。如果我正在 Antigravity 对话中且缺少调试端口参数，请不要强制强杀客户端，提示我对话结束后手动重启一次 Antigravity 即可。

---

## 🎨 日常使用与控制

1. **可视化调优**：向下拉动窗口顶部的**猫娘拉绳挂件**（或进入 **「系统设置 → 本地扩展 → 动态壁纸」**），可自由调整：
   - 玻璃预设：`书卷液态玻璃` / `澄澈高透` / `浓墨磨砂` / `仅对话区透出`
   - 实时滑块：主对话区不透明度、侧边栏玻璃浓度、液态玻璃模糊半径、护眼柔光遮罩
   - 功能开关：
     - **显示顶部猫娘拉绳挂件**
     - **主题模式栏独立 `Wallpaper` 图标开关**：点亮最右侧壁纸画框图标开启动态壁纸；切回前面任意原生或船板配色时自动关闭壁纸舞台，保持纯净纯色外观
     - **模型菜单推理等级滑块**：开启后点开输入框下方模型选择菜单即可在底部拖动切换 `Low` / `Medium` / `High` / `Extra` 等档位
     - **产出文件右键打开文件夹**：开启后右键聊天里的文件链接或本地绝对路径即可「在文件夹中显示 / 用系统默认程序打开 / 复制完整路径」（按住 `Shift + 右键` 可使用原生菜单）
   - 壁纸库：按 `场景 / 视频 / 网页 / 本地导入` 筛选，支持上传本地 `jpg/png/webp/gif/mp4/webm`
2. **自然语言操控**：在 Antigravity 对话中直接提问（会自动匹配内置 Skill）：
   - *“帮我换下一张动态壁纸”*
   - *“搜一下库里有没有赛博朋克或者星空壁纸”*
   - *“把侧边栏调透一些，模糊度改成 20px”*
3. **跨平台 Steam 库提示**：如果 Steam 安装在非常规目录且未被自动扫到，可设置环境变量 `AGY_WE_STEAM_ROOT=<你的 Steam 目录>` 后重启服务，或直接在设置面板导入本地视频/图片使用。

---

## 🛠️ 运维命令速查

```bash
# 查看后台守护服务、船板补丁与插件状态
node install.mjs status

# 按需拉取猫娘额度桌宠并自动打入 Windows 60fps 跟手 + 官方真实额度同步补丁
node install.mjs quota-pet

# 仅安装/更新官方 Sidecar 真实额度同步插件（agy-quota-pet-bridge）
node install.mjs quota-bridge

# 手动启停后台守护服务
node install.mjs start
node install.mjs stop

# 同步更新本地官方船板主题补丁并保留本融合套件
node install.mjs install --update-chuanban

# 修改 client/ 源码后一键热重载到客户端
node install.mjs sync-ui

# 仅卸载本增强扩展（保留纯净船板主题补丁）
node install.mjs uninstall

# 彻底卸载（连同船板主题补丁一并还原为官方原版界面）
node install.mjs uninstall --full
```

---

## 🙏 致谢与开源合规

- **[elysia395/dsh-wallpaper-engine](https://github.com/elysia395/dsh-wallpaper-engine)**（MIT）：参考学习了 `.pkg` 容器头部索引读取、Steam 库探测、`webwallgl` 挂载与 WE API shim 注入设计。
- **[webwallgl](https://www.npmjs.com/package/webwallgl)**（MIT）：核心 WebGL 场景实时渲染库。
- **[Anarcadia/chuanban-antigravity-theme-patch](https://github.com/Anarcadia/chuanban-antigravity-theme-patch)**：提供了优雅的昼夜书卷配色、四层字体引擎、1,940 条界面汉化、Token 统计与 `2.5s` 热重载扩展基础。本仓库不包含其源码，仅在安装时自动按需拉取官方仓并通过 `user/` 钩子协同工作。
- **[LLYSH-HANNARI/antigravity-Codex-Claude-effort-slider](https://github.com/LLYSH-HANNARI/antigravity-Codex-Claude-effort-slider)**（MIT）：提供了模型菜单推理等级滑块核心组件（`client/effort-slider.js`），本项目在其基础上补充了受控生命周期管理及船板汉化/高亮样式兼容。
- **[fornemadepi/Antigravity-Gemini-Quota-Pet](https://github.com/fornemadepi/Antigravity-Gemini-Quota-Pet)**（代码 MIT，立绘素材受上游 `PROVENANCE.md` 限制禁止再分发）：提供可选猫娘额度桌宠扩展能力，本项目仅在用户执行 `quota-pet` 或 `--with-quota-pet` 时按需从上游官方仓库拉取，不重分发其立绘文件。
