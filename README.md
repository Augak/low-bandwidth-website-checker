# Clearpage — Low-Bandwidth Website Checker

Clearpage helps developers spot a few potential barriers for people on limited connections: large HTML or images, missing image alt attributes, and links that return errors. Run the visual interface locally or use the TypeScript command-line tool. It is a quick diagnostic, not a complete performance or accessibility audit.

## Get started

You need Node.js **20.18.1 or newer** and npm. Clone the repository and install dependencies:

```sh
git clone https://github.com/Augak/low-bandwidth-website-checker.git
cd low-bandwidth-website-checker
npm install
```

### Local web interface

```sh
npm run web
```

Open **http://127.0.0.1:4173**, enter a trusted website URL, and run a check. The server listens on your local machine; press Ctrl+C to stop it. To use another port, for example, run `PORT=4174 npm run web` and open http://127.0.0.1:4174.

### Command line

```sh
npm run check -- https://example.com
```

Use a full HTTP(S) URL without embedded credentials. A failed page request produces an error rather than a report.

## What it checks

- **Decoded HTML size:** measures decoded HTML bytes and flags pages over 100 KiB by default. This is not the total network transfer size.
- **Image alternatives:** reports image elements with no `alt` attribute. An empty alt value is appropriate for decorative images; the checker does not judge whether provided alt text is useful.
- **Image sizes:** checks up to 20 unique HTTP(S) image `src` URLs and flags reported sizes over 200 KiB. It reads response headers where available; sizes may be missing or differ from bytes actually transferred.
- **Links:** checks up to 25 unique HTTP(S) links and reports request errors or HTTP errors. Access restrictions or automated-request blocking can cause errors even when a link works in a browser.

The report shows checked-versus-found counts. Resource checks use `HEAD`, falling back to a range request when the server responds with HTTP 405 or 501. Unknown image sizes and resources beyond the sample limits are not treated as passing measurements.

## Automation and budgets

Use `--json` to emit the measured report for scripts. The byte thresholds can be set explicitly, and `--fail-on-issues` exits with code `2` when a sampled image or link has an error, an image lacks alt text, or measured HTML or image size exceeds its configured threshold.

```sh
npm run check -- --json https://example.com
npm run check -- --fail-on-issues --html-threshold-bytes 102400 --image-threshold-bytes 204800 https://example.com
npm run check -- --help
```

Thresholds are non-negative integer byte counts. Exit code `0` means the check completed and, if `--fail-on-issues` was enabled, found none of those issues. Exit code `1` means invalid input or a failed page request. Exit code `2` means sampled issues were found with `--fail-on-issues` enabled. This is a sampled check, not a total page-weight budget.

## Limits and interpretation

- The checker parses initial static HTML; it does not execute JavaScript or measure JavaScript-rendered content, `srcset`, CSS images, scripts, stylesheets, page load time, total transfer, or real-world mobile performance.
- HTML bytes are the UTF-8 byte length of decoded HTML, not network transfer size.
- Image sizes come from response headers and may be missing, inaccurate, or differ from transferred bytes. The checker does not infer an oversized image when its size is unknown.
- Link and image checks are limited to unique URLs found in the HTML and may be blocked by the destination site.

Use browser developer tools or other audits alongside Clearpage for a fuller picture.

## Safety and responsible use

Only check pages and resources you trust and are authorized to access. The checker requests linked resources and follows redirects, including to internal networks. The local interface checks request origins, but that is not comprehensive protection against server-side request forgery (SSRF). **Do not expose it as a public service** without robust SSRF protection, resource limits, and other security controls. Avoid sharing private URLs, tokens, or sensitive report details in public issues.

## Development and contributing

Run the test suite and TypeScript check with:

```sh
npm test
npm run typecheck
```

Tests use local HTTP fixtures. See [CONTRIBUTING.md](CONTRIBUTING.md) for setup, testing expectations, security notes, and pull-request guidance. Bug reports and documentation improvements are welcome via [GitHub Issues](https://github.com/Augak/low-bandwidth-website-checker/issues).

## Project map

- [`src/checker.ts`](src/checker.ts) — page parsing, resource sampling, and report formatting.
- [`src/cli.ts`](src/cli.ts) — command-line options and exit codes.
- [`src/server.ts`](src/server.ts) and [`src/web.ts`](src/web.ts) — local web interface server and startup.
- [`public/index.html`](public/index.html) — interface markup.
- [`tests/`](tests/) — checker, CLI, and web-interface tests.

## License

There is no `LICENSE` file in the repository at this revision. No reuse or redistribution license is stated here; do not infer one.