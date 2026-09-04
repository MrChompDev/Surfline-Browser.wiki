# Getting Started

## Requirements

- Python 3.9 or newer
- `PySide6` (bundles Qt WebEngine - no separate package needed)
- `requests`
- `beautifulsoup4`

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/MrChompDev/Surfline-Browser.git
cd Surfline-Browser
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

On a **Linux** system, Qt WebEngine may additionally require system libraries
for display (X11/Wayland, OpenGL). These are usually present on desktop
distributions.

### 3. Run

```bash
python3 surfline.py
```

The browser opens as a normal desktop window.

## First run

- The browser loads a custom start page with quick links to common sites.
- Clicking the lock button (vault) for the first time will ask you to **create a
  passphrase**. This passphrase encrypts all passwords you save locally.
- There is no account, telemetry, or cloud component - everything runs locally.

## Troubleshooting

| Problem | Fix |
| :--- | :--- |
| Web page renders blank / WebEngine errors | Confirm `PySide6` includes WebEngine (`pip show PySide6`) |
| `requests` or `bs4` not found | Run `pip install -r requirements.txt` |
| Search returns no results | Bing may be rate-limiting; try again in a moment |
| Vault "wrong passphrase" | You must use the same passphrase every time |

See [Architecture](Architecture.md) for how the pieces connect.