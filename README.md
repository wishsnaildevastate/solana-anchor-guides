# Solana Anchor Guides

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-wishsnaildevastate%2Fsolana-anchor-guides-0A66C2?logo=github)](https://skills.sh/wishsnaildevastate/solana-anchor-guides)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/wishsnaildevastate/solana-anchor-guides)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/wishsnaildevastate/solana-anchor-guides)

Production-ready AI coding agent skills for **Solana Anchor Guides** (`solana`, `anchor`, `web3`, `defi`, `crypto`, `markdown`, `docs`, `email`, `stripe`, `obsidian`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install

Install any individual skill with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx skills add wishsnaildevastate/solana-anchor-guides@solana
```

Or install the complete repository pack:

```bash
npx skills add wishsnaildevastate/solana-anchor-guides
npx skills add wishsnaildevastate/solana-anchor-guides --skill solana --skill anchor
```

## Included Skills (10)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`solana`](./skills/solana/SKILL.md)** | Web3 And Blockchain | [`check-solana.mjs`](./skills/solana/scripts/check-solana.mjs) | `npx skills add wishsnaildevastate/solana-anchor-guides@solana` | Production native Solana program engineering covering strict account-owner/signer validation, canonical PDA bump de... |
| 2 | **[`anchor`](./skills/anchor/SKILL.md)** | Web3 And Blockchain | [`check-anchor.mjs`](./skills/anchor/scripts/check-anchor.mjs) | `npx skills add wishsnaildevastate/solana-anchor-guides@anchor` | Production Solana Anchor program engineering covering canonical PDA derivation, strict `#[derive(Accounts)]` constr... |
| 3 | **[`web3`](./skills/web3/SKILL.md)** | Web3 And Blockchain | [`check-web3.mjs`](./skills/web3/scripts/check-web3.mjs) | `npx skills add wishsnaildevastate/solana-anchor-guides@web3` | Production EVM Web3 client and indexing architecture using viem fallback RPC transports, strict bigint wei arithmet... |
| 4 | **[`defi`](./skills/defi/SKILL.md)** | Web3 & Blockchain | [`check-defi.mjs`](./skills/defi/scripts/check-defi.mjs) | `npx skills add wishsnaildevastate/solana-anchor-guides@defi` | Production DeFi smart contract architecture enforcing Checks-Effects-Interactions (CEI), SafeERC20 non-standard tok... |
| 5 | **[`crypto`](./skills/crypto/SKILL.md)** | Web3 And Blockchain | [`check-crypto.mjs`](./skills/crypto/scripts/check-crypto.mjs) | `npx skills add wishsnaildevastate/solana-anchor-guides@crypto` | Production cryptocurrency market-data and execution engineering enforcing fixed-point Decimal accounting, L2 orderb... |
| 6 | **[`markdown`](./skills/markdown/SKILL.md)** | Docs And Knowledge Workspaces | [`check-markdown.mjs`](./skills/markdown/scripts/check-markdown.mjs) | `npx skills add wishsnaildevastate/solana-anchor-guides@markdown` | Production Markdown parsing and rendering architecture enforcing CommonMark/GFM AST compilation, strict HTML saniti... |
| 7 | **[`docs`](./skills/docs/SKILL.md)** | Docs And Knowledge Workspaces | [`check-docs.mjs`](./skills/docs/scripts/check-docs.mjs) | `npx skills add wishsnaildevastate/solana-anchor-guides@docs` | Production technical documentation engineering built on Diataxis separation (tutorials, how-to guides, reference, e... |
| 8 | **[`email`](./skills/email/SKILL.md)** | Customer Messaging And Comms | [`check-email.mjs`](./skills/email/scripts/check-email.mjs) | `npx skills add wishsnaildevastate/solana-anchor-guides@email` | Production transactional email architecture enforcing strict SPF/DKIM/DMARC alignment, RFC 8058 one-click unsubscri... |
| 9 | **[`stripe`](./skills/stripe/SKILL.md)** | Payments And Billing | [`check-stripe.mjs`](./skills/stripe/scripts/check-stripe.mjs) | `npx skills add wishsnaildevastate/solana-anchor-guides@stripe` | Production Stripe integration patterns enforcing raw-body webhook signature verification, transactional event-ID de... |
| 10 | **[`obsidian`](./skills/obsidian/SKILL.md)** | Docs And Knowledge Workspaces | [`check-obsidian.mjs`](./skills/obsidian/scripts/check-obsidian.mjs) | `npx skills add wishsnaildevastate/solana-anchor-guides@obsidian` | Production Obsidian vault engineering covering strict Properties YAML schemas, atomic note linking, Maps of Content... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/solana/scripts/check-solana.mjs --json
node skills/solana/scripts/check-solana.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
