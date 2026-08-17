# NEW Simple YouTube Age Restriction Bypass

<div align="center">
    <img height="80" src="https://github.com/zerodytrash/Simple-YouTube-Age-Restriction-Bypass/raw/main/src/extension/icon/icon_128.png"></img>
    <h1>NEW Simple YouTube Age Restriction Bypass</h1>
    <p><strong>Fixed Scroll Edition</strong> — A fork fixing infinite scroll and comment loading issues</p>
    <br>
    <a href="https://github.com/zerodytrash/Simple-YouTube-Age-Restriction-Bypass" target="_blank">
        <img src="https://img.shields.io/badge/Original_by-Zerody-3455db?style=for-the-badge&logo=github" alt="Original Repository"/>
    </a>
    <a href="https://github.com/zerodytrash/Simple-YouTube-Age-Restriction-Bypass/blob/main/LICENSE" target="_blank">
        <img src="https://img.shields.io/github/license/zerodytrash/Simple-YouTube-Age-Restriction-Bypass?style=for-the-badge&labelColor=1b141f&color=9650b9" alt="license"/>
    </a>
    <img src="https://img.shields.io/badge/status-active-brightgreen?style=for-the-badge&labelColor=141f17&color=2aa745" alt="status"/>
</div>

---

## 📌 About this Project (Disclaimer)

This is an **unofficial fork** of the popular extension [Simple YouTube Age Restriction Bypass](https://github.com/zerodytrash/Simple-YouTube-Age-Restriction-Bypass) originally created by **Zerody**.

> ⚠️ **Important:** The original project is no longer actively maintained by the author due to constant changes to YouTube's API and architecture. This fork was created by the community to fix critical bugs introduced by YouTube in 2024–2026 that broke core site functionality (such as missing comments, broken infinite scroll, and failing video recommendations).

All rights to the original codebase belong to **Zerody** and the contributors of the original repository.

---

## 🛠 What was fixed (Fixes)

The original script relied on aggressive JavaScript interception methods that eventually stopped working correctly with YouTube's dynamic DOM updates. 

The following fixes have been implemented in this version:

### ✅ 1. Fixed Infinite Scroll (Recommendations Feed)
In the original script, the `attach$3` function redefined the `playerResponse` property via `Object.defineProperty` directly on the `Object.prototype`. This prevented YouTube's internal scripts from dynamically appending new elements (videos and comments) to the DOM when scrolling.
- **Solution:** The `Object.prototype` interception has been disabled. The script no longer interferes with YouTube's internal rendering mechanisms.

### ✅ 2. Fixed Comments Loading
The global `window.JSON.parse` interception would crash when processing `continuation` responses (the payloads used to load the next batch of comments). A single failed request would break JSON parsing for the entire page.
- **Solution:** The handler inside the custom `JSON.parse` is now wrapped in a `try...catch` block. If the script fails to process a specific JSON response, it simply returns the original data, allowing the page to continue functioning normally.

### ✅ 3. Improved Adblocker Compatibility
The script no longer conflicts with strict filtering rules from uBlock Origin / AdGuard that block YouTube's telemetry requests (`log_event`, `stats/qoe`). `ERR_BLOCKED_BY_CLIENT` errors no longer crash the script's main execution thread.

---

## 🚀 How to Install

### Userscript (Recommended)

1. Install a userscript manager:
   - [Tampermonkey](https://www.tampermonkey.net/) (Chrome, Firefox, Edge, Opera)
   - [Violentmonkey](https://violentmonkey.github.io/) (Alternative)
2. Download and install the fixed script:
   👉 **[Simple-YouTube-Age-Restriction-Bypass.user.js](./NEW-Simple-YouTube-Age-Restriction-Bypass-(Fixed%20Scroll)-2.5.11.1-fix.user.js)**

### Usage
No further actions are required. All age-restricted videos (18+) will be automatically unlocked when opened. **Make sure to hard-reload the YouTube tab (Ctrl+F5) after installation.**

---

## 🔒 Privacy

This fork uses the exact same methods and endpoints as the original:

1. **API Tricking:** Attempts to access the video using internal YouTube clients (TVHTML5, WEB_CREATOR).
2. **Account Proxy:** If API methods fail, the request is routed to the `youtube-proxy.zerody.one` proxy server, which authenticates using an age-verified Google account.
   - *No credentials from your personal account are sent to the proxy.*
   - *The proxy does not log IP addresses or Video IDs.*
3. **Video Proxy:** For some geo-blocked videos, `ny.4everproxy.com` is used (only to bypass the `gcr=[country]` flag).

> For more details on privacy, please refer to the [original README](https://github.com/zerodytrash/Simple-YouTube-Age-Restriction-Bypass#privacy).

---

## 📺 Supported Platforms

| Platform | Status |
|---|---|
| **YouTube Desktop** (Chrome, Firefox, Edge, Safari) | ✅ Works |
| **YouTube Mobile** (m.youtube.com) | ✅ Works |
| **YouTube Music** | ✅ Works |
| **Android** (via Firefox/Kiwi/Cromite) | ✅ Works |
| **iOS/iPadOS** (via Safari + Userscripts app) | ✅ Works |

---

## 🙏 Acknowledgments

Huge thanks to the original author:

- **[Zerody](https://github.com/zerodytrash)** — for creating this fantastic tool and supporting the open-source community for years.
- All contributors to the original repository who found bugs and proposed ideas.
- The GitHub Issues community for helping analyze the root causes of the `Object.prototype` and `JSON.parse` breakages in modern YouTube environments.

---

## 🤝 Contributing

YouTube is constantly changing its code and API. If you notice the script has stopped working again (e.g., videos won't load or scrolling is broken), please open an **Issue** or submit a **Pull Request** with a description of the fix.

*This project exists thanks to the enthusiasm of the open-source community.*

---

<div align="center">
  <sub>Made with ❤️ by the community. Based on original work by <a href="https://github.com/zerodytrash">Zerody</a>.</sub>
</div>
