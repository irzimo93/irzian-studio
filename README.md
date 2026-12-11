# IRZIAN STUDIO

**Software, Automation & Digital Products**  
**Built with Trust. Made to Last.**  
**ساخته‌شده با اعتماد، ماندگار برای آینده**

IRZIAN STUDIO is the umbrella brand for a long-term digital studio focused on useful software, automation, and original digital products.

## Current release

**Version 0.2.0 — December 2026**

The public website now includes:
- The IRZIAN STUDIO brand foundation and four working divisions.
- A dedicated **MIMO — LITTLE ORBIT** showcase.
- Only the three MIMO items confirmed as created in the collection: #001 STARKEEPER, #002 MOONLIGHT, and #003 STAR GIVER.
- Marketplace labels retained as a dated snapshot from 4 December 2026, not live listing data.

Unconfirmed concepts and unminted designs are intentionally not displayed.

## Project structure

- \`public/\` — static website assets
- \`docs/\` — brand charter, roadmap, governance, and architecture notes
- \`wrangler.toml\` — Cloudflare Pages configuration

## Run locally

Requirements: Node.js and npm.

\`\`\`bash
npm install
npm run dev
\`\`\`

Open the local address printed by Wrangler.

## Deploy to Cloudflare Pages

\`\`\`bash
npm run deploy
\`\`\`

The deploy script runs \`wrangler pages deploy ./public --project-name=irzian-studio\`. The project is a static Cloudflare Pages site; it does not need a build step.

Connect the GitHub repository to the Cloudflare Pages project with:
- Production branch: \`main\`
- Build command: leave empty
- Build output directory: \`public\`

## Deliberate non-goals

The current release does not provide customer accounts, a database, checkout, payment processing, wallet connection, NFT minting, or customer-data collection. These require separate product, security, legal, and operational review before implementation.

## Principles

1. Trust and clarity before growth.
2. Keep the core brand independent of any single product or platform.
3. Add new business lines without breaking existing ones.
4. Protect privacy and collect only necessary data.
5. Document important decisions for future maintainers.
6. Never promise investment returns or guaranteed resale value for digital collectibles.
