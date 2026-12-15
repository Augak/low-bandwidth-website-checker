<p align="center"><img src="assets/checker-mark.svg" width="56" alt="Low-Bandwidth Website Checker mark"></p>
<h1 align="center">Low-Bandwidth Website Checker</h1>
<p align="center">A focused, transparent check of static HTML, selected images, and links.</p>
<p align="center"><img src="assets/checker-banner.svg" alt="Original project banner describing the checker’s three sampled areas: HTML, images, and links. Not a product screenshot."></p>

> This is a focused checker, not a full performance, accessibility, or security audit. It samples resources and reports its limits rather than implying it measured the whole page.

## Contents

- [Quick start](#quick-start)
- [What it checks](#what-it-checks)
- [CLI options](#cli-options)
- [Local web interface](#local-web-interface)
- [Limits and interpretation](#limits-and-interpretation)
- [Safety](#safety)
- [Development](#development)
- [Project map](#project-map)
- [License](#license)

## Quick start

**Requirements:** Node.js 20.18.1 or newer and npm.

```sh
npm install
npm run check -- https://example.com
```

Run the test suite and TypeScript check with:

```sh
npm test
npm run typecheck
```

## What it checks

- **HTML size:** measures decoded HTML bytes and flags pages over 100 KiB by default. This is not the page’s total transfer size.
- **Image alternatives:** reports `<img>` elements without an `alt` attribute. `alt=""` is valid for decorative images.
- **Image sizes:** checks up to 20 unique HTTP(S) URLs found in image `src` attributes. It uses response size headers where available; values over 200 KiB are flagged, and unknown sizes stay unknown.
- **Links:** checks up to 25 unique HTTP(S) links and reports failed requests and HTTP errors. Some sites block automated checks.

For size checks, the tool tries `HEAD` first and falls back to a range request when the server responds that `HEAD` is unsupported.

## CLI options

```sh
npm run check -- [options] <http(s)://url>
```

| Option | What it does |
| --- | --- |
| `-h`, `--help` | Show help. |
| `--json` | Print the measured report as JSON. |
| `--html-threshold-bytes <bytes>` | Set the HTML warning threshold (default `102400`). |
| `--image-threshold-bytes <bytes>` | Set the image warning threshold (default `204800`). |
| `--fail-on-issues` | Exit with code `2` if the report contains issues. |

Thresholds must be non-negative integer byte counts. Exit code `0` means the check completed, `1` means invalid input or a check failure, and `2` means issues were found with `--fail-on-issues` enabled.

For example, to get JSON and use a 150 KiB image threshold:

```sh
npm run check -- --json --image-threshold-bytes 153600 https://example.com
```

## Local web interface

```sh
npm run web
```

Then open `http://127.0.0.1:4173` in your browser. The interface binds to loopback on your machine; set `PORT` to choose a different local port. It is not a hosted scanning service.

## Limits and interpretation

- The analysis uses the initial static HTML response. JavaScript-rendered content, `srcset`, CSS images, scripts, stylesheets, and total transfer size are not measured.
- Only image `src` URLs and anchor links found in that HTML are considered. The checker deduplicates these URLs and inspects at most 20 images and 25 links; the report shows how many unique URLs were found.
- A response header is only an estimate of resource size, not a measurement of bytes transferred to a visitor. Missing size information is reported as unknown, not as an oversized image.
- A request error can mean a site rejected or could not answer the automated request; it does not by itself prove that a link is broken for every visitor.

## Safety

Only check URLs you trust and are authorized to access. The checker requests the page and selected linked resources, follows redirects, and makes outbound network requests. The web interface is intended for local use; do not expose it as a public service without appropriate SSRF protections, resource limits, and security review.

## Development

```sh
npm install
npm run typecheck
npm test
```

Tests use local HTTP fixtures. See [CONTRIBUTING.md](CONTRIBUTING.md) for setup, testing expectations, and pull-request guidance.

## Project map

- [`src/checker.ts`](src/checker.ts) — page parsing, resource sampling, and report formatting.
- [`src/cli.ts`](src/cli.ts) — command-line options and exit codes.
- [`src/server.ts`](src/server.ts) and [`src/web.ts`](src/web.ts) — local web interface server and startup.
- [`public/index.html`](public/index.html) — interface markup.
- [`tests/`](tests/) — checker, CLI, and web-interface tests.

## License

There is no `LICENSE` file in the repository at this revision. No reuse or redistribution license is stated here; do not infer one.
