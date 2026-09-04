# Solana Anchor Program Security, Web3 & DeFi Engineering Guides

Solana Anchor Program Security, Web3 & DeFi Engineering Guides — curated by Wish Snail Devastate (@wishsnaildevastate) covering solana, anchor, web3, defi.

- **Repository**: `wishsnaildevastate/solana-anchor-guides`
- **Skills**: 10 domain-native Agent Skills
- **Stacks**: Markdown / Diataxis Architecture, Frontmatter Contracts & Docs-as-Code Gates (1), Markdown / Obsidian Properties YAML, Wikilinks, Callouts & Dataview Contracts (1), Python / Decimal Orderbook Risk Engine, Slippage Bounds & HMAC-SHA256 Exchange Signing (1), Rust / Anchor (Solana Programs, PDAs & SPL Token-2022 CPI) (1), Rust / Solana Program SDK, PDA Derivation, Compute Budgets & SPL Token-2022 (1), Solidity 0.8.28 / Foundry / EVM Smart Contracts (1), TypeScript / Stripe SDK, Webhook HMAC Verification & Idempotent Ledger Sync (1), TypeScript / Transactional Email, SPF/DKIM/DMARC Alignment & Bounce Suppression (1), TypeScript / unified, remark-gfm, rehype-sanitize & Deterministic AST Compilation (1), TypeScript / viem, EIP-1193 Multi-Provider RPC Failover, SIWE Auth & Reorg-Safe Indexing (1)
- **Diagnostic Runtime**: Node.js ESM built-ins only (`node:fs`, `node:path`) — zero external dependencies, zero network calls, zero subprocesses
- **License**: [MIT](./LICENSE)

## Quick Install

Install the full skill pack with the Agent Skills CLI:

```bash
npx skills add wishsnaildevastate/solana-anchor-guides
```

List available skills or install specific skills selectively:

```bash
npx skills add wishsnaildevastate/solana-anchor-guides --list
npx skills add wishsnaildevastate/solana-anchor-guides --skill solana
npx skills add wishsnaildevastate/solana-anchor-guides --skill solana --skill anchor
```

## Skills Catalog

| # | Skill | Title | Category | Stack Profile | Diagnostic Script | Install Command |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [`solana`](./skills/solana/SKILL.md) | Solana | Web3 And Blockchain | Rust / Solana Program SDK, PDA Derivation, Compute Budgets & SPL Token-2022 | [`check-solana.mjs`](./skills/solana/scripts/check-solana.mjs) | `npx skills add wishsnaildevastate/solana-anchor-guides --skill solana` |
| 2 | [`anchor`](./skills/anchor/SKILL.md) | Anchor | Web3 And Blockchain | Rust / Anchor (Solana Programs, PDAs & SPL Token-2022 CPI) | [`check-anchor.mjs`](./skills/anchor/scripts/check-anchor.mjs) | `npx skills add wishsnaildevastate/solana-anchor-guides --skill anchor` |
| 3 | [`web3`](./skills/web3/SKILL.md) | Web3 | Web3 And Blockchain | TypeScript / viem, EIP-1193 Multi-Provider RPC Failover, SIWE Auth & Reorg-Safe Indexing | [`check-web3.mjs`](./skills/web3/scripts/check-web3.mjs) | `npx skills add wishsnaildevastate/solana-anchor-guides --skill web3` |
| 4 | [`defi`](./skills/defi/SKILL.md) | DeFi | Web3 & Blockchain | Solidity 0.8.28 / Foundry / EVM Smart Contracts | [`check-defi.mjs`](./skills/defi/scripts/check-defi.mjs) | `npx skills add wishsnaildevastate/solana-anchor-guides --skill defi` |
| 5 | [`crypto`](./skills/crypto/SKILL.md) | Crypto | Web3 And Blockchain | Python / Decimal Orderbook Risk Engine, Slippage Bounds & HMAC-SHA256 Exchange Signing | [`check-crypto.mjs`](./skills/crypto/scripts/check-crypto.mjs) | `npx skills add wishsnaildevastate/solana-anchor-guides --skill crypto` |
| 6 | [`markdown`](./skills/markdown/SKILL.md) | Markdown | Docs And Knowledge Workspaces | TypeScript / unified, remark-gfm, rehype-sanitize & Deterministic AST Compilation | [`check-markdown.mjs`](./skills/markdown/scripts/check-markdown.mjs) | `npx skills add wishsnaildevastate/solana-anchor-guides --skill markdown` |
| 7 | [`docs`](./skills/docs/SKILL.md) | Docs | Docs And Knowledge Workspaces | Markdown / Diataxis Architecture, Frontmatter Contracts & Docs-as-Code Gates | [`check-docs.mjs`](./skills/docs/scripts/check-docs.mjs) | `npx skills add wishsnaildevastate/solana-anchor-guides --skill docs` |
| 8 | [`email`](./skills/email/SKILL.md) | Email | Customer Messaging And Comms | TypeScript / Transactional Email, SPF/DKIM/DMARC Alignment & Bounce Suppression | [`check-email.mjs`](./skills/email/scripts/check-email.mjs) | `npx skills add wishsnaildevastate/solana-anchor-guides --skill email` |
| 9 | [`stripe`](./skills/stripe/SKILL.md) | Stripe | Payments And Billing | TypeScript / Stripe SDK, Webhook HMAC Verification & Idempotent Ledger Sync | [`check-stripe.mjs`](./skills/stripe/scripts/check-stripe.mjs) | `npx skills add wishsnaildevastate/solana-anchor-guides --skill stripe` |
| 10 | [`obsidian`](./skills/obsidian/SKILL.md) | Obsidian | Docs And Knowledge Workspaces | Markdown / Obsidian Properties YAML, Wikilinks, Callouts & Dataview Contracts | [`check-obsidian.mjs`](./skills/obsidian/scripts/check-obsidian.mjs) | `npx skills add wishsnaildevastate/solana-anchor-guides --skill obsidian` |

## Skill Summaries & References

| Skill | Summary | References |
| :--- | :--- | :--- |
| [`solana`](./skills/solana/SKILL.md) | Production native Solana program engineering covering strict account-owner/signer validation, canonical PDA bump derivation, checked u64 lamport arithmetic, SPL Token2022 CPIs, and compute-unit discipline. | [Architecture](./skills/solana/references/architecture-rules.md) · [Checklist](./skills/solana/references/verification-checklist.md) |
| [`anchor`](./skills/anchor/SKILL.md) | Production Solana Anchor program engineering covering canonical PDA derivation, strict `#[derive(Accounts)]` constraints, checked arithmetic, rent-safe closure, and SPL `transfer_checked` CPIs. | [Architecture](./skills/anchor/references/architecture-rules.md) · [Checklist](./skills/anchor/references/verification-checklist.md) |
| [`web3`](./skills/web3/SKILL.md) | Production EVM Web3 client and indexing architecture using viem fallback RPC transports, strict bigint wei arithmetic, confirmation-depth finality buffers, parent-hash reorg rollback, and EIP-4361 SIWE authentication. | [Architecture](./skills/web3/references/architecture-rules.md) · [Checklist](./skills/web3/references/verification-checklist.md) |
| [`defi`](./skills/defi/SKILL.md) | Production DeFi smart contract architecture enforcing Checks-Effects-Interactions (CEI), SafeERC20 non-standard token handling, ERC-4626 inflation guards, and Foundry stateful invariant testing. | [Architecture](./skills/defi/references/architecture-rules.md) · [Checklist](./skills/defi/references/verification-checklist.md) |
| [`crypto`](./skills/crypto/SKILL.md) | Production cryptocurrency market-data and execution engineering enforcing fixed-point Decimal accounting, L2 orderbook slippage bounds, stale-quote circuit breakers, and recvWindow-guarded HMAC-SHA256 API signing. | [Architecture](./skills/crypto/references/architecture-rules.md) · [Checklist](./skills/crypto/references/verification-checklist.md) |
| [`markdown`](./skills/markdown/SKILL.md) | Production Markdown parsing and rendering architecture enforcing CommonMark/GFM AST compilation, strict HTML sanitization with protocol allowlists, deterministic heading anchors, and bounded input caps. | [Architecture](./skills/markdown/references/architecture-rules.md) · [Checklist](./skills/markdown/references/verification-checklist.md) |
| [`docs`](./skills/docs/SKILL.md) | Production technical documentation engineering built on Diataxis separation (tutorials, how-to guides, reference, explanation), machine-validated frontmatter ownership, runnable code verification, and CI link integrity. | [Architecture](./skills/docs/references/architecture-rules.md) · [Checklist](./skills/docs/references/verification-checklist.md) |
| [`email`](./skills/email/SKILL.md) | Production transactional email architecture enforcing strict SPF/DKIM/DMARC alignment, RFC 8058 one-click unsubscribe headers, hard-bounce suppression lists, and idempotent queue dispatch. | [Architecture](./skills/email/references/architecture-rules.md) · [Checklist](./skills/email/references/verification-checklist.md) |
| [`stripe`](./skills/stripe/SKILL.md) | Production Stripe integration patterns enforcing raw-body webhook signature verification, transactional event-ID deduplication, integer minor-unit accounting, and server-authoritative entitlement reconciliation. | [Architecture](./skills/stripe/references/architecture-rules.md) · [Checklist](./skills/stripe/references/verification-checklist.md) |
| [`obsidian`](./skills/obsidian/SKILL.md) | Production Obsidian vault engineering covering strict Properties YAML schemas, atomic note linking, Maps of Content (MOCs), Dataview query contracts, and git-clean cross-platform vault synchronization. | [Architecture](./skills/obsidian/references/architecture-rules.md) · [Checklist](./skills/obsidian/references/verification-checklist.md) |

## Repository Layout

Every skill lives under `skills/<slug>/` with five self-contained files:

```text
solana-anchor-guides/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── solana/
        ├── SKILL.md
        ├── package.json
        ├── scripts/check-solana.mjs
        └── references/
            ├── architecture-rules.md
            └── verification-checklist.md
```

## Local Verification

Every diagnostic script runs directly with Node.js (zero `npm install` required) and supports `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node --check skills/solana/scripts/check-solana.mjs
node skills/solana/scripts/check-solana.mjs --json --cwd .
node skills/solana/scripts/check-solana.mjs --schema --cwd .
```

## License

MIT — Copyright (c) Wish Snail Devastate. See [LICENSE](./LICENSE).
