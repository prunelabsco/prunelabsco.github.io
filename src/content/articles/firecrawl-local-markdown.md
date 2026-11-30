---
title: "Firecrawl Local: Web Pages as Markdown"
summary: "Firecrawl's local version turns web pages into markdown on your machine. By default, pages that fail locally go to its cloud."
published: 2026-12-06
category: Repos
---

- Repo: [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)

About 213K stars on GitHub (as of Nov 30, 2026), mainly AGPL-3.0. The SDKs and some UI parts are MIT. I haven't tested it. This comes from the README.

## What the local version does

- `scrape` turns one page into markdown.
- `crawl` saves a site as one markdown file per page.
- `map` lists every URL on a site.

It installs from crates.io, so you need Rust:

```bash
cargo install firecrawl-local
```

`firecrawl-local init` adds it to Claude Code and other AI tools as an MCP server. It backs up each config file first. The MCP server needs Node.js 22 or newer. Search and some other tools still go to Firecrawl Cloud.

## Before you run it

By default, a single-page scrape that won't load on your machine is fetched by Firecrawl Cloud and marked `"source": "firecrawl-cloud"`. To keep everything on your machine:

```bash
export FIRECRAWL_CLOUD=off
```

Check the AGPL license before you ship it inside a product.

## My take

If your agent reads docs every day, start local, with the cloud switched off.
