# QELT Clawbot Skills

A collection of [OpenClaw](https://openclaw.ai)-compatible skills for interacting with the **QELT blockchain ecosystem** — including the QELT blockchain, QXMP Oracle (RWA), Uniswap v4 DEX, smart contract verification, and the QELT Mainnet Indexer.

## Skills

| Skill | Description | APIs |
|-------|-------------|------|
| [`qelt-blockchain`](./qelt-blockchain/SKILL.md) | Query and interact with the QELT blockchain via JSON-RPC | `mainnet.qelt.ai`, `archivem.qelt.ai` |
| [`qelt-rwa-oracle`](./qelt-rwa-oracle/SKILL.md) | Fetch real-world asset (RWA) data and proof-of-reserve from QXMP Oracle | `api.qxmp.ai` |
| [`qelt-dex`](./qelt-dex/SKILL.md) | Interact with Uniswap v4 pools and liquidity on QELT Mainnet | `mainnet.qelt.ai` (on-chain) |
| [`qelt-contracts`](./qelt-contracts/SKILL.md) | Verify and inspect smart contracts on the QELT blockchain | `mnindexer.qelt.ai` |
| [`qelt-indexer`](./qelt-indexer/SKILL.md) | Query indexed blockchain data (blocks, transactions, addresses) | `mnindexer.qelt.ai` |

## Quick Install

```bash
# Install individual skills
clawhub install qelt-blockchain
clawhub install qelt-rwa-oracle
clawhub install qelt-dex
clawhub install qelt-contracts
clawhub install qelt-indexer

# Or install all at once
clawhub install qelt-blockchain qelt-rwa-oracle qelt-dex qelt-contracts qelt-indexer
```

## Alternative: MCP Server

All skills work via `curl`/HTTP calls out of the box. For a richer integration using the official MCP protocol (Claude Desktop, Cursor, etc.), use the companion npm package:

```bash
npx @qelt/mcp-server
```

See [@qelt/mcp-server on npm](https://www.npmjs.com/package/@qelt/mcp-server) for full MCP configuration.

## Network Reference

| Network | Chain ID | RPC | Indexer |
|---------|----------|-----|---------|
| Mainnet | 770 | `https://mainnet.qelt.ai` | `https://mnindexer.qelt.ai` |
| Testnet | 771 | `https://testnet.qelt.ai` | `https://tnindexer.qelt.ai` |

## Authentication

All QELT public APIs are **unauthenticated** — no API keys required for read operations.

For write operations (sending transactions), you must supply a **pre-signed transaction** (raw hex). The skills never request or handle private keys directly.

## Rate Limits

| API | Standard Limit |
|-----|---------------|
| QELT Indexer (`/v1/*`) | 120 req/min |
| QXMP Oracle | Returns `429` with `Retry-After` header |
| Contract Verification | 10 req/hour per IP |

## License

MIT — See individual skill directories for details.
