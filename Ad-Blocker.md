# Ad & Tracker Blocker

Surfline blocks ads and trackers by intercepting network requests and blocking
any that point at known ad/tracker domains.

Source: `blocklist.py`, `interceptor.py`.

## How it works

Every page load fires many sub-requests (scripts, images, analytics beacons).
The `AdBlocker` is installed as a **request interceptor** on the default
`QWebEngineProfile`, so Qt calls `interceptRequest()` for *every* outgoing
request before it is sent.

```python
profile = QWebEngineProfile.defaultProfile()
self.adblocker = AdBlocker()
profile.setUrlRequestInterceptor(self.adblocker)
```

For each request it checks the URL against the blocklist with
`is_blocked(url)`. If it matches, the request is cancelled (`info.block(True)`).

## The blocklist - `blocklist.py`

Two sets of domain fragments:

- `AD_DOMAINS` - major ad networks (DoubleClick, Google Ad Services, Taboola,
  Outbrain, Criteo, etc.).
- `TRACKER_DOMAINS` - analytics/tracking (Google Analytics, Facebook, Hotjar,
  LinkedIn, Bing tracking, etc.).

`is_blocked(url)` lowercases the URL and returns `True` if any fragment appears
anywhere in it.

## Blocked count

`AdBlocker` increments `blocked_count` for every blocked request. The main
window shows this in its title bar (e.g. "Surfline - 127 blocked"), which is a
handy way to verify the blocker is active.

## Scope and limitations

- **Third-party ads/trackers** are blocked well (e.g. pre-roll ads on YouTube).
- **First-party ad slots** (ads served from the site's own domain, like parts of
  CNN) are *not* blocked, because they share the site's domain. A host-based
  blocklist cannot distinguish those without content-level filtering.
- To extend coverage, add more domain fragments to the sets in `blocklist.py`.

## Adding domains

Open `blocklist.py` and add the offending domain fragment to the appropriate
set:

```python
AD_DOMAINS = {
    ...,
    "new-ad-network.com",
}
```