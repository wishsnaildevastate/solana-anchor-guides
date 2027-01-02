# Solidity Foundry Web3 Skills

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-wishsnaildevastate%2Fsolidity-foundry-web3-skills-0A66C2?logo=github)](https://skills.sh/wishsnaildevastate/solidity-foundry-web3-skills)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/wishsnaildevastate/solidity-foundry-web3-skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/wishsnaildevastate/solidity-foundry-web3-skills)

Production-ready AI coding agent skills for **Solidity Foundry Web3 Skills** (`solana`, `anchor`, `web3`, `solidity`, `foundry`, `defi`, `crypto`, `security`, `owasp`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install any skill with the [`skills`](https://www.npmjs.com/package/skills) CLI and run the bundled workspace baseline inspector:

```bash
npx -y skills add wishsnaildevastate/solidity-foundry-web3-skills@solana -y
node .agents/skills/solana/scripts/check-solana.mjs --json
```

Or install the complete repository pack:

```bash
npx -y skills add wishsnaildevastate/solidity-foundry-web3-skills -y
node .agents/skills/solana/scripts/check-solana.mjs --json
```

## Included Skills (9)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`solana`](./skills/solana/SKILL.md)** | Web3 And Blockchain | [`check-solana.mjs`](./skills/solana/scripts/check-solana.mjs) | `npx -y skills add wishsnaildevastate/solidity-foundry-web3-skills@solana -y` | Production native Solana program engineering covering strict account-owner/signer validation, canonical PDA bump de... |
| 2 | **[`anchor`](./skills/anchor/SKILL.md)** | Web3 And Blockchain | [`check-anchor.mjs`](./skills/anchor/scripts/check-anchor.mjs) | `npx -y skills add wishsnaildevastate/solidity-foundry-web3-skills@anchor -y` | Production Solana Anchor program engineering covering canonical PDA derivation, strict `#[derive(Accounts)]` constr... |
| 3 | **[`web3`](./skills/web3/SKILL.md)** | Web3 And Blockchain | [`check-web3.mjs`](./skills/web3/scripts/check-web3.mjs) | `npx -y skills add wishsnaildevastate/solidity-foundry-web3-skills@web3 -y` | Production EVM Web3 client and indexing architecture using viem fallback RPC transports, strict bigint wei arithmet... |
| 4 | **[`solidity`](./skills/solidity/SKILL.md)** | Web3 And Blockchain | [`check-solidity.mjs`](./skills/solidity/scripts/check-solidity.mjs) | `npx -y skills add wishsnaildevastate/solidity-foundry-web3-skills@solidity -y` | Production Solidity 0.8.28 smart-contract engineering enforcing Checks-Effects-Interactions, EIP-712 chain-bound si... |
| 5 | **[`foundry`](./skills/foundry/SKILL.md)** | Smart Contracts & EVM Security | [`check-foundry.mjs`](./skills/foundry/scripts/check-foundry.mjs) | `npx -y skills add wishsnaildevastate/solidity-foundry-web3-skills@foundry -y` | Production EVM smart contract engineering kit targeting Solidity `0.8.28` with `SafeERC20`, EIP-1153 `ReentrancyGua... |
| 6 | **[`defi`](./skills/defi/SKILL.md)** | Web3 & Blockchain | [`check-defi.mjs`](./skills/defi/scripts/check-defi.mjs) | `npx -y skills add wishsnaildevastate/solidity-foundry-web3-skills@defi -y` | Production DeFi smart contract architecture enforcing Checks-Effects-Interactions (CEI), SafeERC20 non-standard tok... |
| 7 | **[`crypto`](./skills/crypto/SKILL.md)** | Web3 And Blockchain | [`check-crypto.mjs`](./skills/crypto/scripts/check-crypto.mjs) | `npx -y skills add wishsnaildevastate/solidity-foundry-web3-skills@crypto -y` | Production cryptocurrency market-data and execution engineering enforcing fixed-point Decimal accounting, L2 orderb... |
| 8 | **[`security`](./skills/security/SKILL.md)** | Auth Identity And Security | [`check-security.mjs`](./skills/security/scripts/check-security.mjs) | `npx -y skills add wishsnaildevastate/solidity-foundry-web3-skills@security -y` | Production application security engineering covering constant-time HMAC webhook verification with replay windows, n... |
| 9 | **[`owasp`](./skills/owasp/SKILL.md)** | Application Security & Hardening | [`check-owasp.mjs`](./skills/owasp/scripts/check-owasp.mjs) | `npx -y skills add wishsnaildevastate/solidity-foundry-web3-skills@owasp -y` | Production application security kit implementing DNS-resolved SSRF egress filtering (`is_global`), constant-time `h... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/solana/scripts/check-solana.mjs --json
node skills/solana/scripts/check-solana.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
