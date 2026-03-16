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

## Connect

```bash
openclaw connect meteora-prime \
  --api https://your-api.com \
  --key "mpk_..." \
  --delegation full_access
```

## Delegation Levels

| Level | What the agent can do |
|-------|----------------------|
| `view_only` | Read balances, positions, get quotes |
| `automation` | Above + rebalance positions |
| `full_access` | Above + deposit, withdraw, swap |

## License

MIT
