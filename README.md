# Orbit Browser

A responsive website-based browsing workspace built with React and Vite. Features include URL/search navigation, tabs, back/forward/reload/home, bookmarks, local history, private tabs, editable shortcuts, themes, and responsive layouts.

## Run locally

Requires Node.js 20+.

```bash
npm install
npm run dev
```

Build with `npm run build`; preview with `npm run preview`.

## Limitations

Orbit is a website, not a standalone browser engine. It displays pages in an iframe and cannot bypass `X-Frame-Options` or Content Security Policy. Some sites block embedding; use **Open externally** to visit them in a regular browser tab. Browser security prevents reading cross-origin page contents, tracking every link clicked inside embedded pages, or controlling the host browser's native history. Orbit records URL navigations made through its own address bar and shortcuts. Private tabs do not add their navigations to Orbit's local history, but are not equivalent to a full browser's private mode or network anonymity.

Bookmarks, theme, shortcuts, and supported history are stored in local storage on this device. No account, paid API, database, or API key is required.

## Vercel

Framework: Vite. Build command: `npm run build`. Output directory: `dist`. The included `vercel.json` configures these settings and an SPA rewrite.
