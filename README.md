# ⚡ HTML → PWA Converter

A fast, zero-dependency, client-side web tool that packages any single-file HTML project into an offline-ready, installable **Progressive Web App (PWA)**—and runs as an installable PWA itself.

🔗 **Live App:** [https://github.io](https://github.io)

---

## ✨ Features
- **100% Client-Side & Private:** Runs completely in your browser with zero server uploads or external libraries.
- **Automatic PWA Injection:** Injects `<link rel="manifest">`, `<link rel="icon">`, `<meta name="theme-color">`, and `navigator.serviceWorker.register('./sw.js')` into your HTML.
- **Offline Service Worker (`sw.js`):** Pre-caches core assets and dynamically caches runtime requests for offline playback.
- **Auto-Generated App Icons:** Renders crisp `icon.svg`, `icon-192.png`, and `icon-512.png` icons directly via HTML5 Canvas.
- **Live Mobile Preview:** Preview your app name, theme color, monogram icon, and `Fullscreen` / `Standalone` display mode before exporting.
- **One-Click `.zip` Bundle:** Packages all 6 required PWA files (`index.html`, `sw.js`, `manifest.json`, `icon.svg`, `icon-192.png`, `icon-512.png`) into a single download.

---

## 🚀 How to Use
1. Open the **[Live Converter](https://github.io)**.
2. Upload or drop your `.html` file.
3. Customize your **App Name**, **Short Name**, **Display Mode** (`Fullscreen` or `Standalone`), **Theme Color**, and **Pre-cache Assets**.
4. Click **Generate PWA files →** and download the `.zip` bundle.
5. Extract all 6 files into the same folder on any HTTPS host (such as **GitHub Pages**, **Netlify**, or **Vercel**) and install your app!

---

## 📦 Exported Bundle Structure
```text
pwa-bundle/
├── index.html       # Your HTML with manifest & Service Worker linked
├── sw.js            # Offline-first Service Worker
├── manifest.json    # Web App Manifest
├── icon.svg         # Scalable vector app icon
├── icon-192.png     # 192×192 PNG icon (Android / Chrome)
└── icon-512.png     # 512×512 PNG splash/install icon
```
