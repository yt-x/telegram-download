# Telegram Media Downloader

一款 Tampermonkey 用户脚本，绕过 Telegram Web 的媒体下载限制，从禁止保存内容的私密频道、群组中下载图片、视频和语音消息。

## 特性

- **绕过下载限制** — 从禁用了保存/下载的 Telegram 频道和群组中下载媒体
- **支持多客户端** — 兼容 Telegram WebK (`/k/*`) 和 WebZ (`/z/*`、`/a/*`)
- **媒体类型全覆盖** — 图片、视频、GIF 动图、语音消息
- **HTTP Range 分块下载** — 大文件内存友好，支持流式写入磁盘（File System Access API）
- **可视化下载管理** — 浮动进度条面板，支持并行下载（默认 2 个并发）、队列排队
- **动态 MIME 检测** — 自动识别真实文件类型，修正扩展名
- **原生风格 UI** — 注入按钮与 Telegram 界面视觉统一，SVG 图标

## 安装

### 前置条件

- 浏览器已安装 [Tampermonkey](https://www.tampermonkey.net/)（或 Violentmonkey、Greasemonkey）

### 步骤

1. 打开 `script.user.js` 或拷贝 `dist/script.user.js` 内容
2. 点击 Tampermonkey 图标 -> 创建新脚本
3. 粘贴内容并保存（Ctrl+S）
4. 访问 [https://web.telegram.org](https://web.telegram.org) 即可使用

或直接点击以下链接安装（如已配置 raw 源）：

```
https://raw.githubusercontent.com/<your-repo>/telegram-download/main/script.user.js
```

## 使用说明

1. 打开 Telegram Web，进入任意频道/群组的媒体查看器（点击图片或视频）
2. 在媒体查看器界面中，下载按钮会自动注入
3. 点击下载按钮开始下载
4. 浮动进度条会显示任务进度，可在面板中管理队列

> 首次下载大文件时，浏览器可能弹出文件保存对话框（File System Access API），选择保存位置后即可流式写入磁盘；若取消或 API 不可用，自动回退为内存 Blob 下载。

## 文件结构

```
telegram-download/
├── script.user.js            # 主脚本（优化版，开发入口）
├── tel_download_upstream.js  # 上游原始脚本（Nestor Qin，参考基线）
├── AGENTS.md                 # AI 代理开发指南
├── CONSTRAINTS.md            # 技术约束与已知问题记录
└── README.md                 # 本文件
```

### 核心模块（`script.user.js`）

| 模块 | 职责 |
|------|------|
| `CONFIG` / `logger` | 全局配置与受控调试日志 |
| `utils` | 哈希、随机 ID、Blob 下载触发、文件名解析、API 嗅探 |
| `DownloadService` | 管理 HTTP Range 分块请求，协调 File System Access API 与 Blob 回退，跟踪活跃的 AbortController |
| `ProgressManager` | 渲染和驱动自定义浮动进度条，管理并行/排队下载 |
| `TelegramUiMount` | 挂载到 WebK 和 WebZ 的 DOM 结构，监控状态并动态注入/修改按钮 |
| `TelegramDownloaderApp` | 编排应用启动、错误边界和轮询循环 |

## 技术要点

### 下载策略

脚本采用分层下载策略：

1. **File System Access API**（首选）— `showSaveFilePicker()` 流式写入磁盘，避免内存溢出
2. **Blob 聚合**（回退）— 分块收集后通过 `<a download>` 触发浏览器下载

### 跨客户端适配

Telegram Web 有 WebK 和 WebZ 两套完全不同的 SPA 架构，脚本通过独立的 DOM 选择器和挂载逻辑分别适配，确保任一客户端不互相影响。

### CORS 处理

通过 JavaScript `fetch()` 发起 HTTP Range 请求逐块获取媒体资源，绕过浏览器直接导航导致的跨域限制。

## 开发

### 约束

- 禁止引入外部依赖（jQuery、Axios 等）— 纯 Vanilla JS
- DOM 操作遵循集中式轮询（`CONFIG.refreshDelay = 500ms`），禁止多实例 `setInterval`
- 所有样式注入使用唯一 ID 去重

详细技术约束见 `CONSTRAINTS.md`，AI 开发指南见 `AGENTS.md`。

### 提交规范

采用 Conventional Commits：

```
feat(webz): enhance video source detection in media viewer
fix(progress): resolve queue stuck on abort
chore: bump version to 1.0.4
```

## 许可证

[GNU GPLv3](https://www.gnu.org/licenses/gpl-3.0.html)

## 致谢

- [Nestor Qin](https://github.com/Neet-Nestor/Telegram-Media-Downloader) — 上游开源项目原作者
- Andrew — 代码结构优化与增强

## 免责声明

本项目仅供学习和研究目的。用户应遵守 Telegram 的服务条款和当地法律法规。作者不对使用本脚本产生的任何后果负责。
