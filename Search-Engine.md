# Search Engine

Surfline uses a **custom search engine** that scrapes Bing's public HTML results
rather than calling a commercial search API. This keeps Surfline free,
dependency-light, and independent of Google.

Source: `search.py`.

## How it works

1. The user types text into the omnibox and presses Enter.
2. `navigate()` decides whether the input is a domain or a search query.
3. For a query, `search()` sends a `GET` to Bing and parses the response.
4. Results are rendered as a **themed HTML page** inside the web view by
   `results_to_html()`.

## URL handling logic

```
if "." in text and not text.startswith("http"):
    text = "https://" + text        # looks like a domain
elif text.startswith("http"):
    text = text                     # explicit scheme passes through
else:
    text = search query             # everything else becomes a search
```

## The scraper - `search(query, max_results)`

- Issues `GET https://www.bing.com/search?q=...` with a browser
  `User-Agent` header.
- Parses each result from the `li.b_algo` elements.
- Extracts the **title** (`h2 a`), **snippet** (`p`), and the real destination.

### Decoding Bing redirects - `_decode_bing(link)`

Bing wraps result URLs in a redirect at `bing.com/ck/a?...u=<base64>`. The
`u` parameter holds the actual URL base64-encoded (with a leading `a1`).
`_decode_bing()`:

1. Extracts `u` from the query string.
2. Strips the `a1` prefix.
3. Adds base64 padding and decodes to the real URL.

```python
b64 = qs.get("u", [""])[0]
if b64.startswith("a1"):
    b64 = b64[2:]
padded = b64 + "=" * (-len(b64) % 4)
return unquote(base64.b64decode(padded).decode("utf-8"))
```

## Rendering - `results_to_html(query, results, colors, fonts)`

Builds a self-contained HTML page styled from the theme tokens:

- Dark ocean background (`colors['bg_light']`).
- A top bar with the `Surfline` brand and the current query.
- Result list with teal title links, coral URLs, and themed snippets.
- A "no results" state when the list is empty.

## Limitations

- **Rate limiting** - Bing can throttle rapid requests. A failed request returns
  an empty list rather than crashing.
- **Result count** - defaults to 10 results (`max_results`).
- **Live scraping** - markup can change upstream; the selectors may need
  updating over time.