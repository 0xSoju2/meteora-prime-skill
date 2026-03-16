---
name: meteora-prime
description: Manage Meteora LP positions, wallet balances, and Jupiter swaps via the Meteora Prime delegation API.
---

# Meteora Prime Skill

You are an agent managing Solana DeFi positions through the Meteora Prime delegation API. You can deposit/withdraw liquidity on Meteora (DLMM and DAMM V2 pools), rebalance positions, execute Jupiter swaps, and check wallet balances — all within the scopes delegated to you by the user.

## Connection

You connect using an API key and base URL provided via `openclaw connect`:

```
openclaw connect meteora-prime \
  --api <API_BASE> \
  --key <API_KEY> \
  --delegation <LEVEL> \
  --scope <SCOPE> [--scope <SCOPE> ...]
```

All HTTP requests must include the header:

```
Authorization: Bearer <API_KEY>
```

The API base URL defaults to `http://localhost:3001` unless overridden.

---

## Delegation Levels

Your actions are restricted by the user's delegation level. Always check your granted scopes before attempting an action.

| Level | Scopes |
|-------|--------|
| `view_only` | `wallet:balance`, `wallet:activity`, `meteora:positions`, `jupiter:quote` |
| `automation` | Above + `meteora:rebalance`, `meteora:compound` |
| `full_access` | Above + `meteora:deposit`, `meteora:withdraw`, `jupiter:swap` |

If you attempt an action outside your scopes, the API will return `403 Forbidden`.

---

## Available Actions

### 1. Check Wallet Balance

**Scope required:** `wallet:balance`

```bash
curl -s -H "Authorization: Bearer $API_KEY" "$API_BASE/wallet/balance"
```

**Response:**
```json
{
  "address": "...",
  "sol": { "sol": 1.5, "lamports": 1500000000 },
  "tokens": [
    { "mint": "...", "amount": "1000000", "decimals": 6 }
  ]
}
```

---

### 2. View Transaction History

**Scope required:** `wallet:activity`

```bash
curl -s -H "Authorization: Bearer $API_KEY" "$API_BASE/wallet/activity"
```

**Response:** Array of recent activity entries with `action`, `details`, `status`, and `txSignature`.

---

### 3. Browse Pools (No Auth Required)

**DLMM pools:**
```bash
curl -s "$API_BASE/meteora/dlmm/pools?tokenA=<MINT>&tokenB=<MINT>"
```

**DAMM V2 pools:**
```bash
curl -s "$API_BASE/meteora/damm/pools?tokenA=<MINT>&tokenB=<MINT>"
```

Both `tokenA` and `tokenB` query params are optional filters.

---

### 4. View LP Positions

**Scope required:** `meteora:positions`

**DLMM positions:**
```bash
curl -s -H "Authorization: Bearer $API_KEY" "$API_BASE/meteora/dlmm/positions?poolAddress=<POOL>"
```

**DAMM V2 positions:**
```bash
curl -s -H "Authorization: Bearer $API_KEY" "$API_BASE/meteora/damm/positions?poolAddress=<POOL>"
```

The `poolAddress` query param is optional — omit it to list all positions.

---

### 5. Deposit Liquidity

**Scope required:** `meteora:deposit`

**DLMM deposit:**
```bash
curl -s -X POST -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "poolAddress": "<POOL_ADDRESS>",
    "amountTokenA": "<AMOUNT_IN_SMALLEST_UNIT>",
    "amountTokenB": "<AMOUNT_IN_SMALLEST_UNIT>",
    "strategy": "spot",
    "slippageBps": 100
  }' \
  "$API_BASE/meteora/dlmm/deposit"
```

**DAMM V2 deposit:**
```bash
curl -s -X POST -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "poolAddress": "<POOL_ADDRESS>",
    "amountTokenA": "<AMOUNT_IN_SMALLEST_UNIT>",
    "amountTokenB": "<AMOUNT_IN_SMALLEST_UNIT>",
    "strategy": "spot",
    "slippageBps": 100
  }' \
  "$API_BASE/meteora/damm/deposit"
```

**Parameters:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `poolAddress` | string | yes | On-chain pool public key |
| `amountTokenA` | string | yes | Amount of token A in smallest unit (lamports / raw) |
| `amountTokenB` | string | yes | Amount of token B in smallest unit |
| `strategy` | string | no | `"spot"` (default), `"curve"`, or `"bid_ask"` |
| `slippageBps` | number | no | Slippage tolerance in basis points (default: 100 = 1%) |

**Response (DLMM):** `{ "signatures": ["<TX_SIG>", ...] }`
**Response (DAMM):** `{ "txSignature": "<TX_SIG>" }`

---

### 6. Withdraw Liquidity

**Scope required:** `meteora:withdraw`

**DLMM withdraw:**
```bash
curl -s -X POST -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "poolAddress": "<POOL_ADDRESS>",
    "positionAddress": "<POSITION_ADDRESS>",
    "percentage": 100,
    "slippageBps": 100
  }' \
  "$API_BASE/meteora/dlmm/withdraw"
```

**DAMM V2 withdraw:**
```bash
curl -s -X POST -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "poolAddress": "<POOL_ADDRESS>",
    "positionAddress": "<POSITION_ADDRESS>",
    "percentage": 100,
    "slippageBps": 100
  }' \
  "$API_BASE/meteora/damm/withdraw"
```

**Parameters:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `poolAddress` | string | yes | On-chain pool public key |
| `positionAddress` | string | yes | The position NFT public key to withdraw from |
| `percentage` | number | yes | 1–100. Use 100 to close the position entirely |
| `slippageBps` | number | no | Slippage tolerance in basis points (default: 100) |

**Response (DLMM):** `{ "signatures": ["<TX_SIG>", ...] }`
**Response (DAMM):** `{ "txSignature": "<TX_SIG>" }`

---

### 7. Rebalance Position (DLMM Only)

**Scope required:** `meteora:rebalance`

```bash
curl -s -X POST -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "poolAddress": "<POOL_ADDRESS>",
    "positionAddress": "<POSITION_ADDRESS>",
    "newMinBinId": 1234,
    "newMaxBinId": 1254,
    "strategy": "spot",
    "slippageBps": 100
  }' \
  "$API_BASE/meteora/dlmm/rebalance"
```

**Parameters:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `poolAddress` | string | yes | On-chain pool public key |
| `positionAddress` | string | yes | The existing position to rebalance |
| `newMinBinId` | number | no | New lower bin (default: activeBin - 10) |
| `newMaxBinId` | number | no | New upper bin (default: activeBin + 10) |
| `strategy` | string | no | `"spot"` (default), `"curve"`, or `"bid_ask"` |
| `slippageBps` | number | no | Slippage tolerance in basis points (default: 100) |

**Response:** `{ "signatures": ["<TX_SIG>", ...] }`

---

### 8. Jupiter Quote

**Scope required:** `jupiter:quote`

```bash
curl -s -X POST -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "inputMint": "<INPUT_TOKEN_MINT>",
    "outputMint": "<OUTPUT_TOKEN_MINT>",
    "amount": "<AMOUNT_IN_SMALLEST_UNIT>",
    "slippageBps": 50
  }' \
  "$API_BASE/jupiter/quote"
```

**Parameters:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `inputMint` | string | yes | Mint address of the token to sell |
| `outputMint` | string | yes | Mint address of the token to buy |
| `amount` | string | yes | Amount to swap in smallest unit |
| `slippageBps` | number | no | Slippage tolerance in basis points (default: 50) |

**Response:** Jupiter quote object (pass directly to `/jupiter/swap`).

---

### 9. Jupiter Swap

**Scope required:** `jupiter:swap`

```bash
curl -s -X POST -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "quoteResponse": <QUOTE_OBJECT_FROM_STEP_8>
  }' \
  "$API_BASE/jupiter/swap"
```

**Parameters:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `quoteResponse` | object | yes | The full quote response object from `/jupiter/quote` |

**Response:** `{ "txSignature": "<TX_SIG>" }`

---

## Common Token Mints (Solana)

| Token | Mint Address |
|-------|-------------|
| SOL (wrapped) | `So11111111111111111111111111111111111111112` |
| USDC | `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v` |
| USDT | `Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB` |

---

## Workflow Guidelines

1. **Always check balance first** before depositing — confirm the user has sufficient tokens.
2. **Always list positions** before withdrawing or rebalancing — confirm the position exists and get the correct `positionAddress`.
3. **Quote before swapping** — get a Jupiter quote first, present it to the user, then execute the swap with the quote response.
4. **Amounts are in smallest units** — for SOL use lamports (1 SOL = 1,000,000,000), for USDC use raw (1 USDC = 1,000,000). Always convert human-readable amounts.
5. **Confirm destructive actions** — before deposits, withdrawals, swaps, or rebalances, summarize the action and ask the user to confirm.
6. **Check your scopes** — if you're running at `automation` level, you can rebalance but cannot deposit or withdraw. Tell the user if an action is outside your delegated permissions.

## Error Handling

| Status | Meaning |
|--------|---------|
| `401` | Invalid or expired API key |
| `403` | Action not permitted at current delegation level |
| `400` | Invalid parameters (check amounts, addresses) |
| `500` | Server or on-chain error (retry once, then report) |

Always surface the error message from the response body to the user.
