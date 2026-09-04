# Repository Layout

```
Surfline-Browser/
├── surfline.py        # Entry point; run: python3 surfline.py
├── app.py             # Main browser window (SurflineWindow)
├── theme.py           # Design tokens (COLORS, FONTS, RADIUS_*)
├── search.py          # Bing-backed custom search engine
├── blocklist.py       # Ad/tracker domain lists + is_blocked()
├── interceptor.py     # AdBlocker request interceptor
├── vault.py           # Encrypted password vault (stdlib crypto)
├── vaultui.py         # Vault / passphrase dialogs and window
├── wiki/              # Documentation pages (this wiki)
├── data/              # Local runtime data (git-ignored; vault files)
├── README.md          # Project readme
├── requirements.txt   # Python dependencies
└── .gitignore
```

## File responsibilities

| File | Purpose |
| :--- | :--- |
| `surfline.py` | Bootstraps the Qt app and shows the main window. |
| `app.py` | The full browser UI: tabs, nav bar, omnibox, web view, and connections to search / blocker / vault. |
| `theme.py` | Single source of truth for colors, fonts, and radii. |
| `search.py` | Fetches Bing results, decodes redirects, renders a themed results page. |
| `blocklist.py` | Data + `is_blocked()` used to decide which requests to cancel. |
| `interceptor.py` | Qt interceptor that blocks requests flagged by the blocklist. |
| `vault.py` | Pure-Python encryption and CRUD over saved credentials. |
| `vaultui.py` | Qt dialogs and window for the vault. |

## Data folder

`data/` is created at runtime (first vault use) and holds the encrypted vault
files. It is listed in `.gitignore` and never committed.

## Notes

- Modules are flat at the project root so imports are simple
  (`from search import ...`, `from vault import ...`).
- Adding a feature usually means editing `app.py` for UI and adding a focused
  module for logic (matching the `vault.py` / `vaultui.py` split).