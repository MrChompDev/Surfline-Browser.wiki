# Architecture

Surfline is structured as a small set of focused modules. The entry point
(`surfline.py`) creates the Qt application and shows the main window defined in
`app.py`.

## Module overview

| Module | Responsibility | Depends on |
| :--- | :--- | :--- |
| `surfline.py` | Entry point; creates `QApplication` and `SurflineWindow` | `app`, PySide6 |
| `app.py` | Main `SurflineWindow(QMainWindow)`; tab bar, nav bar, web view, UI wiring | theme, search, interceptor, vault, vaultui |
| `theme.py` | Design tokens (`COLORS`, `FONTS`, `RADIUS_*`) | none |
| `search.py` | Bing-backed search; fetches + parses results into HTML | requests, bs4 |
| `blocklist.py` | Ad/tracker domain lists + `is_blocked()` helper | none |
| `interceptor.py` | `AdBlocker(QWebEngineUrlRequestInterceptor)` | blocklist, PySide6 WebEngineCore |
| `vault.py` | Encrypted password storage (stdlib-only crypto) | stdlib only |
| `vaultui.py` | Vault/passphrase dialogs and window | theme, vault, PySide6 |

## Startup flow

1. `surfline.py` sets `sys.path` to the project root and instantiates
   `QApplication`.
2. `SurflineWindow` builds a vertical layout: tab bar, navigation bar, web view.
3. The default `QWebEngineProfile` gets an `AdBlocker` request interceptor so
   every network request is checked against the blocklist.
4. `home_page()` renders the themed start page into the web view.

## Key classes

### `SurflineWindow(QMainWindow)` - `app.py`

Owns the tab strip, the omnibox, navigation buttons, and the single
`QWebEngineView`. Exposes:

- `navigate()` - omnibox URL/search routing.
- `home_page()` - renders the custom start page.
- `new_tab()` - placeholder; currently re-renders the home page.
- `open_vault()` / `save_password()` / `autofill()` - vault integration.
- `update_url()` - keeps the omnibox in sync with the current page.

### `AdBlocker(QWebEngineUrlRequestInterceptor)` - `interceptor.py`

Runs `is_blocked(url)` on every request and blocks matches. Tracks a running
`blocked_count` shown in the window title.

### Vault - `vault.py` / `vaultui.py`

`vault.py` is the pure logic layer. `vaultui.py` provides the dialogs
(`PassphraseDialog`, `SavePasswordDialog`) and the `VaultWindow` table view.

## Data storage

The vault writes encrypted files under a `data/` folder next to the project
root (ignored by git). See [Password Vault](Password-Vault.md).

See [Design System](Design-System.md) for theming and
[Repository Layout](Repository-Layout.md) for the file tree.