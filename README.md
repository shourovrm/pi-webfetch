# pi-webfetch

Web page content extraction for pi.

Registers `web_fetch` and `fetch_page_content` tools. Uses Readability + Turndown for high-quality HTML→markdown conversion. Handles PDFs, plain text, and falls back to Jina Reader for JS-rendered pages.

## Setup

No API key required.

## Install

```bash
pi install git:github.com/shourovrm/pi-webfetch
```

## Tool: `web_fetch`

Fetch a URL and extract readable content as markdown. Supports HTML, PDFs, and plain text.

| Parameter | Type | Description |
|-----------|------|-------------|
| `url` | string | URL to fetch |

## Tool: `fetch_page_content`

Fetch a URL and extract content with configurable max length.

| Parameter | Type | Description |
|-----------|------|-------------|
| `url` | string | URL to fetch |
| `maxLength` | number | Max content chars (1000-50000) |
