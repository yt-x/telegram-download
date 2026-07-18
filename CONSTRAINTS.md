# CONSTRAINTS.md

This document serves as a knowledge repository tracking technical constraints, browser limitations, SPA quirks, and lessons learned while developing the **Telegram Media Downloader**.

---

## ⚠️ Known Technical Constraints

### 1. Cross-Origin (CORS) & Browser Download Blocking
* **The Constraint**: Directly triggering an `<a>` tag download on high-definition video files inside an iframe or secured cross-origin domain (like Telegram's media CDNs) often results in a CORS block or fails to download, instead forcing the browser to play it or opening it in a new blank tab.
* **The Solution**: 
  * Use **Range-based Chunk Fetching** (`Range: bytes=X-`). By requesting the resource chunk-by-chunk in background JavaScript thread via `fetch()`, we bypass the browser's direct rendering triggers.
  * Once completed, we construct a client-side `Blob` and let the user download the unified blob.

### 2. File System Access API Pitfalls (`showSaveFilePicker`)
* **The Constraint**: Standard downloads require caching the *entire* media file into browser RAM as a unified Blob before writing it to the disk. For large files (e.g., >500MB videos), this easily triggers "Out of Memory" crashes on low-end systems.
* **The Quirks**:
  * `showSaveFilePicker` solves this by streaming directly to disk, but it only works in **Secure Contexts (HTTPS)**, under **Top-Level Frames**, and must be triggered by an **Explicit User Gesture** (like a click event).
  * If the script attempts to call this API asynchronously (e.g., after a promise resolves without direct connection to the click event stack), the browser will reject it as "SecurityError".
* **Mitigation**: 
  * The script employs a structured fallback: if `showSaveFilePicker` fails, is rejected by security policies, or is cancelled by the user, it gracefully degrades to standard memory-buffered blob compilation (`utils.triggerBlobDownload`).

### 3. Telegram SPA Dynamic Lifecycle & DOM Instability
* **The Constraint**: Telegram is an extremely heavy Single Page Application (SPA). Channels, chats, stories, and the media viewer overlay are dynamically created and destroyed based on routing and user scrolling.
* **The Solution**: 
  * Static event listeners (e.g., on `DOMContentLoaded` or simple target elements) will fail immediately as soon as the user navigates.
  * The script uses a lightweight, optimized **500ms polling loop** (`TelegramUiMount.tick()`) to check for the presence of media overlays and inject download elements. 
  * Keep the `tick()` function highly defensive. Never assume an element or its children exist. Use optional chaining (`?.`) liberally.

### 4. Dynamic MIME Detection and File Extensions
* **The Constraint**: Telegram media streams sometimes return generic `application/octet-stream` headers, or the URL itself does not end with the correct extension (e.g., returning `.ogg` instead of `.mp3` for voice messages, or mislabeling mp4 container formats).
* **Mitigation**:
  * The script inspects the response headers' `Content-Type` on the first chunk response. 
  * It dynamically rewrites the destination file extension based on the actual MIME type (e.g., converting container extension formats on-the-fly) to prevent users from saving files with corrupted or missing file types.

---

## 🚫 Critical Anti-Patterns (Do NOT do these!)

1. **Do NOT use `setInterval` inside targeted UI binders**:
   * Rely entirely on the global central orchestrator timer (`CONFIG.refreshDelay`). Creating multiple competing intervals in sub-elements will lead to DOM lag, duplicate buttons, and severe memory leaks.
   
2. **Do NOT append styles globally in every `tick`**:
   * Always check for existence using unique IDs (e.g., `document.getElementById(STYLE_ID)`) before appending `<style>` tags to `<head>`. Doing this dynamically in a loop will bloat the DOM.

3. **Do NOT block the Main Thread during stream chunk compilation**:
   * When handling heavy chunks, avoid CPU-bound operations in synchronous blocks. Rely on async/await and chunk-by-chunk stream routing.
