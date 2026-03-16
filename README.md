# meteora-prime

OpenClaw skill for managing Solana DeFi positions through the Meteora Prime delegation API.

## What it does

- Deposit/withdraw liquidity on Meteora DLMM and DAMM V2 pools
- Rebalance DLMM positions
- Execute token swaps via Jupiter
- Check wallet balances and activity

## Install

```bash
openclaw skill install 0xSoju2/meteora-prime-skill
```

Or manually:

```bash
git clone https://github.com/0xSoju2/meteora-prime-skill.git ~/.openclaw/skills/meteora-prime
```

## Quick Start

Once installed, the agent just needs your API key:

```
> deposit 0.5 SOL into the SOL-USDC DLMM pool

Agent: I need your Meteora Prime API key to get started.
       You can generate one at your dashboard under "Connect Agent".

> here's my key: mpk_abc123... and the API is at https://api.meteora-prime.com

Agent: Connected! Let me check your permissions...
       ✓ Level: full_access
       ✓ Wallet: 7xK...abc (2.4 SOL, 150 USDC)
       ✓ Open positions: 1 DLMM (SOL-USDC)

       Ready to deposit 0.5 SOL into SOL-USDC. Proceed?
```

The agent automatically discovers its delegation level and scopes — no manual `--scope` flags needed.

## Delegation Levels

| Level | What the agent can do |
|-------|----------------------|
| `view_only` | Read balances, positions, get quotes |
| `automation` | Above + rebalance positions |
| `full_access` | Above + deposit, withdraw, swap |

## License

MIT
