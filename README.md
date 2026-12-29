# openpanama

A tiny, config-driven ebook search client written in [Blood](https://blood-lang.org/).
It queries shadow-library catalogues and torrent indexes **in parallel**, tries every
mirror/proxy for each source, and reports per-source failures without stopping the rest.

> **Disclaimer** — openpanama hosts no files. It only asks public search pages for
> links and prints titles, URLs and magnet links. It is not affiliated with, or
> endorsed by, any site it queries. All trademarks belong to their owners. What you
> download and how you use it is your responsibility.

## Why this design

- **Sources are data, not code.** `sources.json` holds mirrors, search paths and
  result regexes. When a mirror dies or a site changes HTML, edit JSON — no rebuild.
- **No network in tests.** `Fetcher` is a Blood service; production provides
  `Fetcher.Curl`, tests provide `Fetcher.Stub` with canned responses.
- **One broken source never blocks the others.** Sources are searched with
  `std.tasks.par_map`; each returns an `Outcome` that carries either hits or a
  human-readable note explaining every mirror that was tried and how it failed.
- **Bypasses Italian DNS blocks by default.** curl resolves through Cloudflare DoH
  (`--doh-url`), so AGCOM DNS hijacking stops returning its "Sito Illegale" page;
  `--no-doh` restores the system resolver. The tool still detects AGCOM pages,
  parked domains and anti-bot challenges and names them in the failure note.
- **Fallbacks for gated sites.** If direct curl gets a Cloudflare/CAPTCHA page or a
  transport error, the fetcher retries through the public `r.jina.ai` reader
  (`X-Return-Format: html`) and, for blocked HTTP responses, through the user's running
  Ardia browser (`ardia browse script`). This is what makes Z-Library, LibGen.li and
  1337x return results from an Italian connection. Disable with `--no-reader` /
  `--no-browser`. Ardia is optional: if it is not installed the original error is shown.
- **Clean titles.** Numeric/named HTML entities (`&#8220;`, `&amp;`, …) are decoded and
  common UTF-8/Latin-1 mojibake (`Ã³`, `â€™`, …) is repaired before printing.
- **Live progress.** On a TTY, stderr shows a spinner (`⠋ searching 10 sources — 3/10 done`)
  plus a green `✓ name — N hit(s)` / red `✗ name — failed` line as each source finishes.
  When stderr is redirected the spinner is skipped so logs stay clean; `--no-progress`
  forces it off, `--json` never shows it.
- **No hits is not a failure.** A mirror whose result page explicitly says "No hits"
  is reported as `[OK] ... — no results for this query` instead of failing.
- **No bundled content.** No magnets, no cached HTML, no cover images are committed.

## Install & build

Requires [Blood](https://github.com/anomalyco/blood) (tested with 0.0.25) and `curl`.

```sh
blood check
blood test
blood build -o openpanama
./openpanama dante -h
```

Or run directly from the repo root (where `sources.json` lives):

```sh
blood run -- dante
```

## Usage

```text
openpanama [options] <query>

  --config <path>   sources file (default: $OPENPANAMA_CONFIG or ./sources.json)
  --timeout <sec>   per-mirror curl budget (default: 10)
  --lang <code>     language substituted in {lang} templates (default: it)
  --limit <n>       override max_results for every source
  --insecure        pass -k to curl (ignore self-signed certificates)
  --no-doh          use the system resolver instead of Cloudflare DoH
  --no-reader       do not fall back to r.jina.ai reader on blocked pages
  --no-browser      do not fall back to the Ardia browser on blocked pages
  --no-color        plain output without ANSI colors (also honours $NO_COLOR)
  --no-progress     hide the live spinner and per-source progress lines
  --json            machine-readable output
  -h, --help        show help
```

Examples (`--no-color` or `NO_COLOR=1` for plain logs):

```sh
openpanama "divina commedia"
openpanama -t 5 "calvino" --lang it
OPENPANAMA_PROXY=http://127.0.0.1:8080 openpanama "pirandello"
```

Output is grouped per source, with ANSI colors by default: bold red `[FAIL]` titles,
bold green `[OK]` titles, bold summary, dim "open manually" links. Use `--no-color` or
`NO_COLOR=1` for plain logs.

```text
openpanama · "dante" · 3/9 sources answered · 15 hits

[OK] The Pirate Bay  (https://thepiratebay10.xyz)
  1. Dante - The Divine Comedy (5 versions) (epub, mobi)
     https://thepiratebay10.xyz/torrent/8920266/...
     magnet:?xt=urn:btih:EDBB...

[FAIL] LibGen
  tried: https://libgen.is: curl: (7) ...; https://libgen.rs: HTTP 404; ...
  open manually: https://libgen.is/search.php?req=dante...
```

Exit status is `0` when at least one source answered, `1` when every source failed,
`2` for usage/config errors. A `[FAIL]` block always says *why* and gives the search
URL to open manually.

## `sources.json`

```json
{
  "sources": [
    {
      "name": "The Pirate Bay",
      "mirrors": ["https://thepiratebay10.xyz", "https://thepiratebay.xyz"],
      "search": "/search/{q}/1/99/601",
      "item_regex": "(?s)<a href=\"([^\"]*/torrent/[0-9]+/[^\"]+)\" title=\"Details for [^\"]*\">([^<]+)</a>.{0,400}?<a href=\"(magnet:\\?xt=urn:btih:[^\"]+)\"",
      "link_group": 1,
      "title_group": 2,
      "magnet_regex": "magnet:\\?xt=urn:btih:[^\"&]+",
      "max_results": 5
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `name` | Display name. |
| `mirrors` | Base URLs tried in order; the first one returning parsed hits wins. |
| `search` | Path template joined to a mirror. `{q}` = URL-encoded query, `{lang}` = language code. |
| `item_regex` | Pattern run on the whole response; each match is one result. |
| `link_group` | Capture group (1-based) holding the result link. |
| `title_group` | Capture group holding the title. |
| `magnet_regex` | Optional pattern run on each match to extract a magnet link. |
| `link_prefix` | Empty/`@mirror`: join relative links to the working mirror. Otherwise a literal prefix (e.g. `https://archive.org/details/`). |
| `lang_code` | Optional per-source override of `--lang` (Archive.org uses `ita`). |
| `max_results` | Maximum hits kept per source (default 5). |

Adding a catalogue or a proxy mirror is one JSON object. No code changes.

### Current source notes (Dec 2026)

- **Anna's Archive** shut down its official catalogue on 16 Dec 2026. Two replacements
  are configured: **WeLib** (`welib.gl`/`welib.st`/`welib.org`), an independent fork
  holding Anna's Archive's collection (currently behind a CAPTCHA), and the
  **`annas-archive.is` mirror**, an unofficial copycat that still returns live search
  results (never enter account keys or payment details there).
- **LibGen / Z-Library / 1337x / MIRCREW** are frequently DNS-blocked in Italy (AGCOM)
  and/or sit behind anti-bot checks. openpanama names the reason; use a VPN, custom
  DNS, or a mirror.
- **Archive.org**, **LiberLiber** and **The Pirate Bay** (via its proxies) are the most
  reliably scriptable sources right now.

## Tests

```sh
blood test
```

All tests run against `Fetcher.Stub` and fixtures embedded in `search_tests.blood`;
none touch the network. Coverage includes URL encoding, mirror fallback, magnet
extraction, all-mirrors-failed notes, AGCOM/anti-bot detection, bad regex handling,
config parsing and `{lang}` overrides.

## License

MIT — see [LICENSE](LICENSE).
