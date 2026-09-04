# Glossary

## Browser / UI terms

| Term | Meaning |
| :--- | :--- |
| **Omnibox** | The single input field that handles both URLs and search queries. |
| **Web view** | The `QWebEngineView` that renders web content. |
| **Start page** | Surfline's custom themed home page with quick links. |
| **Ad blocker** | The interceptor that blocks requests to ad/tracker domains. |

## Naming

Surfline is part of a nautical-themed suite (also seen in Nautilus OS). The
name "Surfline" evokes riding waves on the open web.

## Search

| Term | Meaning |
| :--- | :--- |
| **Scraper** | A component that fetches and parses a page rather than using an API. |
| **Result snippet** | A short text summary shown under a search result title. |
| **Bing redirect** | The `bing.com/ck/a?...` URL wrapper that must be decoded to reach the real destination. |

## Vault / security

| Term | Meaning |
| :--- | :--- |
| **Passphrase** | The secret you set to encrypt/decrypt the vault. |
| **Salt** | Random bytes mixed into key derivation to make the same passphrase produce different keys. |
| **PBKDF2** | A password-based key derivation function (applies many hash iterations). |
| **HMAC** | A keyed hash used here for keystream generation and integrity. |
| **CTR (counter) mode** | A stream-cipher construction that XORs a keystream with the plaintext. |
| **Keystream** | The pseudo-random bytes generated and XOR'd with the message. |
| **Ciphertext** | The encrypted output. |

## Repository

| Term | Meaning |
| :--- | :--- |
| **Standalone** | Run independently, without the rest of Nautilus OS. |
| **Theme token** | A named value (color, font, radius) in `theme.py`. |

See [Architecture](Architecture.md) for how the modules connect.