# HelperCove.com — Download Copy (clean, stamped)

Clean, stamped downloads of the free [HelperCove](https://helpercove.com) tools. **Use them offline:** each file is one self-contained page with its security policy intact.

`dist/<slug>.html` is the tool page. `dist/models/<id>/` holds model files for tools that use a small local AI model.

**Never edit these files by hand.** They are generated from the annotated source in [HelperCove.com-Reference-Copy](https://github.com/HelperCove/HelperCove.com-Reference-Copy).

## Verify a file

1. Replace the 64-hex stamp after `SHA-256 (dist):` with `PENDING_STAMP`.
2. Take the SHA-256 of the result.
3. It must equal the stamp. The same hash is listed in `manifests/tools.json` and on the live status page.

## Links

- Website and tools: <https://helpercove.com/>
- Status, sizes and stamps: <https://helpercove.com/status.html>
- Live downloads: `https://helpercove.com/dist/<slug>.html`

## Funding

Donations only. No ads, no trackers, no paid sponsors.

- Ko-fi: <https://ko-fi.com/helpercove>
- GitHub Sponsors: <https://github.com/sponsors/HelperCove>
- Open Collective: <https://opencollective.com/helpercove>

## Licence

GNU AGPL-3.0 (`LICENSE`). Copyright (c) 2026 David Roberts / HelperCove. The HelperCove name and logo are not part of the licence (`TRADEMARKS.md`). The Open Trust Kit is MIT.

Contact: <hello@helpercove.com>.
