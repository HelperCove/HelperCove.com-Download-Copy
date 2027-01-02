# HelperCove.com — Download Copy (clean, stamped)

Clean, stamped downloads of the free [HelperCove](https://helpercove.com) tools. **Use them offline:** each file is one self-contained page with its security policy inside. This repo holds **182 tool pages and 16 site pages** (home, about, privacy, contact, terms, status, sponsors, and 9 category pages such as `pdf-tools` and `image-tools`).

[![Tools](https://img.shields.io/badge/tools-182%20published-brightgreen)](https://helpercove.com/status.html) [![Licence](https://img.shields.io/badge/licence-AGPL--3.0-blue)](LICENSE)

**Never edit these files by hand.** They are generated from the annotated source in [HelperCove.com-Reference-Copy](https://github.com/HelperCove/HelperCove.com-Reference-Copy). The Reference repo also has the audit ledgers, review reports and screenshots.

## What is here

| Path | Contents |
|---|---|
| `dist/<slug>.html` | One file per tool and site page. Open it in a browser to use it with no network connection. |
| `dist/models/<id>/` | Small local AI model files for the 2 AI tools. |
| `manifests/tools.json` | Sizes, security profile, status, build date and SHA-256 stamp for each tool. |
| `LICENSE` | GNU AGPL-3.0 licence. |
| `TRADEMARKS.md` | Policy for the HelperCove name and logo. |

Security profiles: 118 pages are **P0** (no AI, no network), 18 are **P2** (no AI; WASM or workers allowed, still no network), and 2 are **P1** (small local AI model; each has a no-AI twin). 159 tools show `PASSING` status and 23 are `BUILT-NOT-SIGNED` (not yet signed).

## Verify a file

1. Replace the 64-hex stamp after `SHA-256 (dist):` with `PENDING_STAMP`.
2. Take the SHA-256 of the result.
3. It must equal the stamp. The same hash is listed in `manifests/tools.json` and on the live status page.

To check all files at once, run `python -I scripts/build_and_stamp.py --dist-repo ../HelperCove.com-Download-Copy --verify` in the Reference Copy.

## Links

- Website and tools: <https://helpercove.com/>
- Status, sizes and stamps: <https://helpercove.com/status.html>
- Live downloads: `https://helpercove.com/dist/<slug>.html`
- Source, audits and screenshots: <https://github.com/HelperCove/HelperCove.com-Reference-Copy>

## Funding

Funded by donations. There are no sponsors at this time. No ads anywhere, and no sponsor content on the tools or main pages. If HelperCove gets sponsors in the future, their logos would appear only at the end of the About page and on the Sponsors page. No trackers, no affiliate links.

- Ko-fi: <https://ko-fi.com/helpercove>
- GitHub Sponsors: <https://github.com/sponsors/HelperCove>
- Open Collective: <https://opencollective.com/helpercove>

## Licence

GNU AGPL-3.0 (`LICENSE`). Copyright (c) 2026 David Roberts / HelperCove. The HelperCove name and logo are not part of the licence (`TRADEMARKS.md`). The Open Trust Kit is MIT.

Contact: <hello@helpercove.com>.
