# Rhino PWA Starter

Reusable mobile-first PWA starter for Rhino staff tools.

## Start A New App

From PowerShell:

```powershell
Copy-Item C:\Projects\pwa-starter C:\Projects\new-app-name -Recurse
cd C:\Projects\new-app-name
npm run dev
```

Then open:

```text
http://127.0.0.1:8010/
```

You can override the port when needed:

```powershell
$env:PORT=8020; npm run dev
```

## Included Defaults

- Mobile-first phone shell
- Rhino warm off-white, charcoal, red, navy, green, and gold palette
- 8px panels, buttons, inputs, and cards
- Bottom action bar
- PWA manifest and service worker
- Local preview server with auto-refresh
- Local preview service worker/cache cleanup
- One-time Add to Home Screen install modal
- Local device persistence pattern with `localStorage`
- Production service worker update checks and automatic refresh
- Install-ready icon wiring

## Customize Per App

Update these first:

- `package.json` app name
- `manifest.webmanifest` name, short name, and description
- `sw.js` cache name
- `index.html` title, app copy, and app-specific logic
