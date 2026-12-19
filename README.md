# Orbit Browser

Orbit is a polished, responsive browsing workspace that runs as a website. It is built with React and Vite and does not require a paid API, API key, account, database, or browser extension.

## Features

- Responsive browser chrome with tab switching, new tabs, and close-tab controls.
- Address bar that accepts URLs or sends search terms to Google.
- Back, forward, reload, and home controls for navigation initiated inside Orbit.
- Website shortcuts with add and remove controls.
- Bookmarks saved locally, with individual removal.
- Local browsing history for URL navigations initiated through Orbit, with individual removal and clear-all.
- Private tabs that do not add Orbit-initiated navigations to local history.
- Dark and light themes, with preferences saved locally.
- Session recovery: regular tabs and their back/forward stacks are restored after reopening Orbit; private tabs are excluded.
- Bookmark backup: export bookmarks as JSON and import a previous Orbit JSON backup.
- Restore the default homepage shortcut collection from Settings.
- Installable progressive web app (PWA) with a home-screen app experience and cached app-shell fallback when offline.
- Configurable Google, Bing, or DuckDuckGo search.
- Keyboard shortcuts: Ctrl/⌘ + L (focus address bar), Ctrl/⌘ + T (new tab), Ctrl/⌘ + W (close tab), Ctrl/⌘ + D (bookmark), Ctrl/⌘ + R (reload), Alt + ← / → (back/forward).
- Responsive desktop and mobile layouts.
- No external service credentials or paid APIs.

## Run locally

Requires Node.js 20 or newer.

```bash
npm install
npm run dev
```

Create a production build:

```bash
npm run build
npm run preview
```

## Deploy to Vercel

The project uses Vite. Vercel settings:

- Framework preset: Vite
- Build command: `npm run build`
- Output directory: `dist`
- Install command: `npm install`

The included `vercel.json` sets the build command, output directory, and SPA rewrite.

## Important browser limitations

Orbit is a website-based browsing interface, not a standalone browser engine like Chromium, Firefox, or Safari.

- Pages are displayed in an iframe. Some sites block embedding with Content Security Policy or X-Frame-Options. Use **Open in new tab** to visit those sites in the host browser.
- Browser security prevents Orbit from reading arbitrary cross-origin page contents, intercepting every link click, or controlling the host browser's native back/forward history.
- Orbit's history tracks navigations started through its own address bar and shortcuts; it cannot reliably record navigation that happens inside an embedded third-party page.
- Private tabs prevent Orbit from saving their own navigations to Orbit's local history. They are not equivalent to a full browser's private mode, and do not provide network anonymity or erase data stored by websites or the host browser.
- Bookmarks, theme preferences, shortcuts, supported history, and the non-private tab session are stored in this browser's local storage. Export bookmarks before clearing browser site data if you want a portable backup. Clearing site data for Orbit will remove them.

## Project structure

```
.
├── index.html
├── package.json
├── vercel.json
├── vite.config.js
└── src
    ├── main.jsx
    └── styles.css
```
