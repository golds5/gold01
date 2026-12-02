# KZ Sites

Local list of KZ back offices (BO) and MP brands, with a login panel.

## Run (local only, don't deploy)

Open `kz-sites/index.html` in your browser. Or serve it on your own machine only:

```
cd kz-sites && python3 -m http.server 8000 --bind 127.0.0.1
```

Then go to http://127.0.0.1:8000.

## Logins

- **BO login** box at the top: type username and password once. They save as you type.
- **Add login** on any MP brand: optional, empty by default. Only brands with a saved login show Copy buttons.
- Passwords are hidden by default. 👁 shows/hides. Copy shows "Copied" for 2 seconds.
- **Clear saved logins** removes the BO login and all brand logins.

Logins live only in this browser's `localStorage` (keys `kzsites.boLogin`, `kzsites.mpLogins`).
They are never written to code, files or git. Another browser, profile or port starts empty.
Anyone using your browser profile can read them, so only use this on your own machine.

## Site list

Edit `sites.js` (CSV, one row = one MP brand). Source: Slack canvas "KZ Sites", read 2 Dec 2026.
Do not add the blocked-site `?s=` token. It rotates.
