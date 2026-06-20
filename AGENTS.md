# Documentation project instructions

## About this project

- This is the documentation site for ACAAS ("ALL CAPS AS A SERVICE"), built on [Mintlify](https://mintlify.com)
- ACAAS is a fictional API: `api.acaas.example.com` and the support addresses are not real
- The API source lives in the sibling `acaas` repo; check there before documenting endpoint behavior
- Pages are MDX files with YAML frontmatter
- Configuration lives in `docs.json`
- Run `mint dev` to preview locally
- Run `mint broken-links` to check links

## Terminology

- The product is **ACAAS**, styled in all caps; the tagline is "ALL CAPS AS A SERVICE"
- Endpoints are referred to by path (`/v1/shout`, `/v1/scream`, `/v1/whisper`, `/v1/emphasize`)
- Use "API key", not "token"; it travels in the `X-API-Key` header
- Use "rate limit" (two words) for the quota; the `status` ladder is `ok` → `approaching_limit` → `at_limit`

## Style preferences

- Use active voice and second person ("you")
- Keep sentences concise — one idea per sentence
- Use sentence case for headings
- Bold for UI elements: Click **Settings**
- Code formatting for file names, commands, paths, and code references
- The product voice is playful; keep examples runnable and copy-paste ready

## Content boundaries

- Don't document real credentials or production infrastructure — there are none
- Mark `/v1/emphasize` as experimental and non-deterministic wherever it appears
- Keep the error theme bullhorn-flavored (`NO_BULLHORN_ISSUED`, `BULLHORN_REVOKED`, `AMPLIFIER_OVERLOADED`)
