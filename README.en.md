# IT Toolbox

[简体中文](README.md) · English | [Upstream toolbox](https://ittool.pp.ua)

A developer utilities suite built with React, Vite, TypeScript and Cloudflare Pages Functions. Most formatting, encoding, text and image tools work in the browser; network lookups and AI features require the backend. Do not submit sensitive input to these tools.

## Quick start

Use Node.js 22 and pnpm 9 (the manifest pins 9.0.0).

```bash
git clone https://github.com/NornsInteractive/it-toolbox.git
cd it-toolbox
pnpm install
pnpm dev
```

Open http://localhost:5173, browse categories or press Ctrl/Cmd+K to search, enter sample data and inspect the output. Favorite useful tools, view history, and switch language or theme. Try `{"hello":"world"}` in JSON Formatter. The PWA caches some assets, but online features still require connectivity.

For backend debugging, copy `wrangler.example.toml` to an ignored local `wrangler.toml`, configure your own test resources, run `pnpm build` then `pnpm pages:dev` in a second terminal. Vite proxies /api to 127.0.0.1:8788.

```bash
pnpm typecheck
pnpm lint
pnpm build
pnpm preview
```

## Configuration and hosting

For your own Cloudflare Pages project: build `pnpm build`, output `dist`, root /, bindings `CACHE` (KV), `AI` (Workers AI), and optional runtime Secret `EXCHANGE_API_KEY` for exchange rates. Production settings belong in Dashboard, not committed credentials or frontend bundles. AI input goes to the backend model; manually review generated code, SQL and commands. Third-party network tool results can change. Verify account and existing website before any deployment; `pnpm deploy` targets an `it-toolbox` project, so test in an isolated preview first. Charges depend on actual usage.

## Tool families

Actual registered tools are listed in `src/registry.ts`; counts and the original roadmap can differ between versions.

| Family | Examples |
|---|---|
| Formatting | JSON, Markdown, YAML, XML, SQL, CSS/JS, TOML, CSV |
| Encoding | Base64, URLs, JWT, HTML entities, Hex, Unicode, Morse, binary, ROT13, Punycode, ASCII |
| Cryptography | Hashes, AES, RSA, HMAC, Bcrypt, SSH keys, JWT generation/signature, certificate parsing |
| Network/HTTP | IP, DNS, URLs, status codes, headers, MIME, subnets, UA, cURL, HTTP API testing, WHOIS/TLS |
| Text | Naming, regex, statistics, diff, escaping, Cron, similarity, lines, JSON-to-types |
| Color | Picker, gradients, palettes, contrast, color blindness, Tailwind palettes, shadows |
| Date/time | Timestamps, date arithmetic, time zones, durations, calendar |
| Generators | UUID, passwords, NanoID, ULID, ObjectID, fake data, QR/barcodes, placeholders |
| Units and math | Base conversion, currency, units, ratios, expressions, primes, GCD/LCM |
| AI assistance | Explain/review code, generate regex/SQL/schema/mock data/commit messages, translation and naming |
| Image processing | Compression, conversion, resize, SVG optimization, data URIs, favicon, EXIF and colors |
| Developer workflow | .gitignore, licenses, README, conventional commits, semver, OpenAPI, Schema, metadata, sitemap/robots, changelog |
| Data and frontend | JSONPath, JSON/CSV, JSON tables/merge, HTML preview, Flexbox/Grid, CSS animation, QR scanning |

## Source and contributions

`src/tools/` contains tools and meta; `src/registry.ts` registers tools. `src/pages/ToolPage.tsx` handles lazy loading, `packages/core/` houses shared logic, and `functions/api/` contains Hono endpoints. Add a tool on a separate feature branch: create meta.ts and index.tsx, register it, add its lazy-load mapping and submit a PR.

- [Quick start](docs/QUICKSTART.md)
- [Architecture](docs/ARCHITECTURE.md)
- [API](docs/API.md)
- [Deployment](docs/DEPLOYMENT.md)
- [Changelog](docs/changelog/)
- [Development roadmap](docs/IT-Toolbox-开发路线图-v3.md)

Upstream [Zoroaaa/it-toolbox](https://github.com/Zoroaaa/it-toolbox) · [Feedback](https://github.com/Zoroaaa/it-toolbox/issues) · [MIT license](LICENSE) (Copyright An).
