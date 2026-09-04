# Surfline Browser Wiki

**Surfline** is a standalone web browser written in pure Python with
[PySide6](https://doc.qt.io/qtforpython/) (Qt WebEngine). It ships as an
independent, reusable project and also lives inside
[Nautilus OS](https://github.com/MrChompDev/Nautilus) as its first app.

## Quick facts

| | |
| :--- | :--- |
| Language | Python 3.9+ |
| UI framework | PySide6 >= 6.5 (Qt 6, includes WebEngine) |
| Search | Custom Bing-backed scraper (no Google) |
| Privacy | Ad + tracker blocker, encrypted password vault |
| Entry point | `python3 surfline.py` |
| License | MIT |

## Pages

- **[Getting Started](Getting-Started.md)** - requirements, installation, running.
- **[Architecture](Architecture.md)** - how the browser fits together.
- **[Search Engine](Search-Engine.md)** - the custom Bing-backed search.
- **[Ad & Tracker Blocker](Ad-Blocker.md)** - the request interceptor.
- **[Password Vault](Password-Vault.md)** - encrypted local storage.
- **[Design System](Design-System.md)** - theme tokens and styling.
- **[Repository Layout](Repository-Layout.md)** - every file explained.
- **[Glossary](Glossary.md)** - terms and naming.