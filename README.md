# ACAAS documentation

The documentation site for **ACAAS** — _ALL CAPS AS A SERVICE_, the premier API for making text LOUDER. Built with [Mintlify](https://mintlify.com).

> ACAAS is a fictional API used to demo a documentation-as-code workflow. The `api.acaas.example.com` server and support addresses are not real.

The companion API source lives in a sibling repo, [`acaas`](https://github.com/sarahcstringer/acaas).

## What's here

- **Guides** — landing page, quickstart, and end-to-end cookbook recipes
- **Reference** — errors, rate limiting, and the experimental emphasis model
- **API Reference** — endpoint pages generated from `openapi.json`
- **Changelog** — release notes via Mintlify `<Update>` blocks

Configuration lives in `docs.json`; pages are MDX files with YAML frontmatter.

## Local development

Install the [Mintlify CLI](https://www.npmjs.com/package/mint):

```bash
npm i -g mint
```

Run the preview server from the repo root (where `docs.json` lives):

```bash
mint dev
```

Your local preview is available at `http://localhost:3000`.

To check for broken links before opening a pull request:

```bash
mint broken-links
```

## AI-assisted writing

This repo ships with the Mintlify documentation skill so AI coding tools (Claude Code, Cursor, Windsurf, and others) have component reference, writing standards, and workflow guidance on hand. To refresh or install it yourself:

```bash
npx skills add https://mintlify.com/docs
```

## Publishing

Changes pushed to the default branch deploy to production automatically via the Mintlify GitHub app.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to propose changes.

## License

[MIT](LICENSE)
