# AGENTS.md

Welcome, AI Agent! You are working on the **Telegram Media Downloader** project. This repository contains a powerful browser userscript designed to bypass Telegram's media download restrictions (such as in private channels or groups where saving content is disabled).

---

## 🛠️ Architecture Overview

The project currently contains two primary scripts:
1. `script.user.js`: The highly optimized, modularized, and enhanced version with a unified progress bar manager and task controller. This is the **active entry point** for development.
2. `tel_download_upstream.js`: The legacy/upstream script by Nestor Qin, preserved as a baseline reference. Do not modify this file unless specifically instructed to sync with upstream updates.

### Core Modules in `script.user.js`
* **`CONFIG` & `logger`**: Global settings and controlled debugging logs.
* **`utils`**: General helpers including hashing, random ID generation, blob download triggers, file name parsing, and API capability sniffing.
* **`DownloadService`**: Manages HTTP Range-based chunk requests, coordinates with the File System Access API or Blob fallbacks, and keeps track of active abort controllers.
* **`ProgressManager`**: Renders and drives custom floating progress bars in Telegram's UI for parallel/queued downloads.
* **`TelegramUiMount`**: Hooks into the DOM structures of both **WebK** and **WebZ** applications, monitors the state, and dynamically injects/modifies buttons.
* **`TelegramDownloaderApp`**: Orchestrates application boot, error boundaries, and polling loops.

---

## ⚙️ Development Guidelines

1. **DOM Selectors & App Variants**:
   * Telegram Web operates in two completely distinct SPA architectures: **WebK** (url pattern: `/k/`) and **WebZ** (url pattern: `/z/` or `/a/`).
   * When editing selectors or injection hooks in `TelegramUiMount`, always verify which client you are targeting and ensure your modifications do not break the counterpart client.

2. **Tampermonkey Header Synchronization**:
   * When introducing updates, always check the metadata block (`// ==UserScript==`) in `script.user.js`.
   * Increment the `@version` tag according to semantic versioning guidelines.
   * Update or append authors/credits as appropriate (e.g., maintaining Andrew & Nestor Qin's original attributions).

3. **No External Dependencies**:
   * To keep compatibility high and injection latency low, **do not import external libraries** (like jQuery, Axios, etc.) via `@require`.
   * Stick to pure, modern Vanilla JS (ES6+), native `fetch`, and standard Web APIs.

4. **Code Quality & Style**:
   * Maintain the clean, object-oriented/class-based separation structure in `script.user.js`.
   * Wrap utility operations inside the `utils` object or their corresponding service instances rather than creating loose global variables.

---

## 📋 Common Workflow Commands

Since this is a client-side userscript, there are no heavy compiler steps. To commit changes:
```bash
# Add modifications
git add script.user.js

# Format commit message following Conventional Commits, e.g.:
git commit -m "feat(webz): enhance video source detection in media viewer"
```
