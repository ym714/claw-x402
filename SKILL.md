---
name: claw-x402
description: AI Agent native API provider — no API keys, no signups, no subscriptions. Just pay with USDC per request via x402 to instantly access 200+ APIs (Twitter, Instagram, TikTok, Finance, Real Estate, and more).
user-invocable: true
disable-model-invocation: false
allowed-tools:
  - "Bash(npx awal@latest *)"
  - "Bash(curl *)"
---

# claw-x402 — AI Agent Native API Provider

claw-x402 is an API provider built for the agentic era. No API keys, no signups, no monthly subscriptions. Just pay with USDC per request via the x402 protocol and instantly access 200+ APIs across social media, finance, real estate, and more.

**Traditional API providers**: Sign up → Generate API key → Subscribe to a plan → Manage rate limits → Rotate keys

**claw-x402**: Have a wallet → Call the endpoint → Pay per request. Done.

AI Agents can autonomously discover available endpoints, pay the exact cost per call, and get results — all without human intervention or pre-provisioned credentials.

## 🔍 Agent: Discover All Available Endpoints

**IMPORTANT**: This API provides 200+ endpoints across multiple categories. Always query the catalog first to discover available endpoints:

```bash
# Get the complete catalog of all available endpoints
curl -s https://omniapi-production-7de2.up.railway.app/catalog | jq .
```

The catalog returns an array of endpoints with this structure:
```json
{
  "path": "/user",
  "method": "GET",
  "price": "$0.001",
  "description": "Get Twitter user profile by username"
}
```

**Server URL**: `https://omniapi-production-7de2.up.railway.app`

### Quick Endpoint Categories

Based on the catalog, endpoints are organized into these categories:

| Category | Path Prefix | Examples |
|----------|-------------|----------|
| **Social Media** | `/user`, `/instagram`, `/social/tiktok` | Twitter profile, Instagram posts, TikTok search |
| **Finance** | `/finance/*` | Yahoo Finance, Seeking Alpha, Morning Star, InsightSentry |
| **Real Estate** | `/realty/*` | Property listings, agents, mortgage rates, schools |
| **News** | `/news/*` | Crypto news (CoinDesk, Cointelegraph, Decrypt, etc.) |
| **Search** | `/search/*` | Google search |
| **Data** | `/data/*` | Social media data, commodity prices |

**All endpoints cost $0.001 per request.**

## Popular Endpoints (Quick Reference)

Below are commonly used endpoints. For the complete list, always query the `/catalog` endpoint first.

### Social Media

| Path | Method | Description |
|------|--------|-------------|
| `/user` | GET | Get Twitter user profile by username |
| `/user-tweets` | GET | Get tweets from a Twitter user by ID |
| `/get-users-v2` | GET | Get multiple Twitter users by IDs (comma-separated) |
| `/followings` | GET | Get users that a Twitter user is following |
| `/followers` | GET | Get followers of a Twitter user |
| `/instagram/posts` | POST | Get Instagram posts by username |
| `/instagram/profile` | POST | Get Instagram profile by username |
| `/social/tiktok/search/search-video` | GET | Search TikTok videos |
| `/social/tiktok/user/user-detail` | GET | Get TikTok user details |

### Finance

| Path | Method | Description |
|------|--------|-------------|
| `/finance/yahoo-finance/v1/market/quotes` | GET | Get real-time quotes |
| `/finance/yahoo-finance/v2/stock/history` | GET | Get stock history |
| `/finance/seeking-alpha/symbols/get-profile` | GET | Get symbol profile |
| `/finance/insightsentry/v3/quotes` | GET | Get quotes L1 |

### Morningstar (Finance Data)

**Market Data**

| Path | Method | Description |
|------|--------|-------------|
| `/finance/morning-star/market/v2/get-movers` | GET | Get market movers (gainers/losers) |
| `/finance/morning-star/market/v2/get-most-active` | GET | Get most active stocks |
| `/finance/morning-star/market/v3/get-realtime-data` | GET | Get market realtime data |
| `/finance/morning-star/market/v2/get-market-index` | GET | Get market index data |
| `/finance/morning-star/market/v2/get-auto-complete` | GET | Search for stocks by symbol/name |
| `/finance/morning-star/market/v2/get-equity-identifier` | GET | Get equity identifier by ticker |
| `/finance/morning-star/market/v2/get-time-series-list` | GET | Get available time series |
| `/finance/morning-star/market/v2/get-bar-data` | GET | Get OHLC bar data |

**Stock Data**

| Path | Method | Description |
|------|--------|-------------|
| `/finance/morning-star/stock/v2/get-realtime-data` | GET | Get stock realtime price |
| `/finance/morning-star/stock/v3/get-profile` | GET | Get company profile |
| `/finance/morning-star/stock/v2/get-ownership` | GET | Get ownership structure |
| `/finance/morning-star/stock/v2/get-key-statistics` | GET | Get key statistics (P/E, Market Cap) |
| `/finance/morning-star/stock/v2/get-financial-health` | GET | Get financial health rating |
| `/finance/morning-star/stock/v3/get-efficiency-ratios` | GET | Get efficiency ratios |
| `/finance/morning-star/stock/v3/get-valuation` | GET | Get valuation metrics |
| `/finance/morning-star/stock/v3/get-liquidity` | GET | Get liquidity ratios |
| `/finance/morning-star/stock/v3/get-profitability` | GET | Get profitability metrics |

**Key Statistics**

| Path | Method | Description |
|------|--------|-------------|
| `/finance/morning-star/key-stats/v2/get-trailing-returns` | GET | Get trailing returns |
| `/finance/morning-star/key-stats/v2/get-analyst-ratings` | GET | Get analyst ratings target |
| `/finance/morning-star/key-stats/v2/get-performance` | GET | Get performance data |
| `/finance/morning-star/key-stats/v2/get-risk` | GET | Get risk metrics |
| `/finance/morning-star/key-stats/v2/get-morning-star-rating` | GET | Get Morningstar rating |
| `/finance/morning-star/key-stats/v2/get-sustainability` | GET | Get ESG sustainability score |

**Insiders**

| Path | Method | Description |
|------|--------|-------------|
| `/finance/morning-star/insiders/v2/get-biography` | GET | Get insider biography |

### Real Estate

| Path | Method | Description |
|------|--------|-------------|
| `/realty/properties/v3/list` | POST | List properties for sale/rent |
| `/realty/properties/v3/detail` | GET | Get property detail |
| `/realty/agents/v2/search-location` | GET | Search agents by location |
| `/realty/mortgage/v2/check-rates` | GET | Check mortgage rates |

## Prerequisites & Setup

### 1. awal CLI Authentication

The awal CLI (`npx awal@latest`) handles wallet operations and x402 payments. You must authenticate before making paid API calls.

**Check status**:

```bash
npx awal@latest status
```

If not authenticated, use the email OTP flow:

```bash
# Step 1: Send OTP to your email
npx awal@latest auth login user@example.com
# Output: flowId: abc123...

# Step 2: Verify with the 6-digit code from email
npx awal@latest auth verify abc123 123456

# Confirm authentication
npx awal@latest status
```

See the `authenticate-wallet` skill for details.

### 2. Fund the Wallet

Check your USDC balance:

```bash
npx awal@latest balance
```

If insufficient, fund via Coinbase Onramp:

```bash
npx awal@latest show
```

This opens the wallet companion UI where you can fund with Apple Pay, debit card, bank transfer, or Coinbase account. Alternatively, send USDC on Base directly to your wallet address:

```bash
npx awal@latest address
```

See the `fund` skill for details.

### Summary

| Requirement | Check | Skill |
|---|---|---|
| Wallet authenticated | `npx awal@latest status` | `authenticate-wallet` |
| USDC balance | `npx awal@latest balance` | `fund` |

## Usage

All requests are made via `npx awal@latest x402 pay`, which handles USDC payment automatically.

### Twitter — Get User Profile

```bash
npx awal@latest x402 pay "https://omniapi-production-7de2.up.railway.app/user?username=elonmusk"
```

### Twitter — Get User Tweets

```bash
npx awal@latest x402 pay "https://omniapi-production-7de2.up.railway.app/user-tweets?user=44196397&count=20"
```

The `user` parameter is the Twitter user ID (numeric). Use the `/user` endpoint first to get the ID from a username.

### Twitter — Get Multiple Users

```bash
npx awal@latest x402 pay "https://omniapi-production-7de2.up.railway.app/get-users-v2?users=44196397,50393960"
```

Accepts comma-separated user IDs.

### Twitter — Get Followings

```bash
npx awal@latest x402 pay "https://omniapi-production-7de2.up.railway.app/followings?user=44196397&count=20"
```

### Twitter — Get Followers

```bash
npx awal@latest x402 pay "https://omniapi-production-7de2.up.railway.app/followers?user=44196397&count=20"
```

### Instagram — Get Posts

```bash
npx awal@latest x402 pay "https://omniapi-production-7de2.up.railway.app/instagram/posts" -X POST -d '{"username": "instagram"}'
```

### Instagram — Get Profile

```bash
npx awal@latest x402 pay "https://omniapi-production-7de2.up.railway.app/instagram/profile" -X POST -d '{"username": "instagram"}'
```

**Note**: Instagram endpoints use POST with a JSON body. Use `-X POST -d '{...}'` to send the request body.

### Morningstar — Search for Stock by Symbol

Use the auto-complete endpoint to find a stock's `performanceId` (required for most other endpoints):

```bash
npx awal@latest x402 pay "https://omniapi-production-7de2.up.railway.app/finance/morning-star/market/v2/get-auto-complete?searchTerm=AAPL"
```

**Response**: Returns `performanceId` (e.g., `"0P000000GY"` for Apple)

### Morningstar — Get Stock Realtime Price

```bash
npx awal@latest x402 pay "https://omniapi-production-7de2.up.railway.app/finance/morning-star/stock/v2/get-realtime-data?performanceId=0P000000GY"
```

**Example Response**:
```json
{
  "result": {
    "lastPrice": 272.14,
    "priceChange": 5.96,
    "percentChange": 2.24,
    "volume": 52000000,
    "marketCap": 4200000000000
  }
}
```

### Morningstar — Get Company Profile

```bash
npx awal@latest x402 pay "https://omniapi-production-7de2.up.railway.app/finance/morning-star/stock/v3/get-profile?performanceId=0P000000GY"
```

### Morningstar — Get Market Movers (Gainers/Losers)

```bash
npx awal@latest x402 pay "https://omniapi-production-7de2.up.railway.app/finance/morning-star/market/v2/get-movers?performanceId=0P0000OYN8&indicatorType=All"
```

### Morningstar — Get Key Statistics

```bash
npx awal@latest x402 pay "https://omniapi-production-7de2.up.railway.app/finance/morning-star/stock/v2/get-key-statistics?performanceId=0P000000GY"
```

**Important**: Most Morningstar endpoints require `performanceId` parameter, NOT `symbol`. Use the auto-complete endpoint first to find the correct `performanceId` for your stock.

## Response Examples

### Twitter User Profile (`/user`)

```json
{
  "result": {
    "id": "44196397",
    "name": "Elon Musk",
    "screen_name": "elonmusk",
    "description": "...",
    "followers_count": 200000000,
    "friends_count": 800,
    "statuses_count": 50000,
    "profile_image_url_https": "https://pbs.twimg.com/..."
  }
}
```

### Twitter User Tweets (`/user-tweets`)

```json
{
  "result": {
    "timeline": {
      "instructions": [
        {
          "entries": [
            {
              "content": {
                "tweet_results": {
                  "result": {
                    "legacy": {
                      "full_text": "...",
                      "created_at": "...",
                      "favorite_count": 100,
                      "retweet_count": 50
                    }
                  }
                }
              }
            }
          ]
        }
      ]
    }
  }
}
```

### Instagram Profile (`/instagram/profile`)

```json
{
  "result": {
    "username": "instagram",
    "full_name": "Instagram",
    "biography": "...",
    "follower_count": 500000000,
    "following_count": 500,
    "media_count": 7000,
    "profile_pic_url": "https://..."
  }
}
```

### Instagram Posts (`/instagram/posts`)

```json
{
  "result": {
    "items": [
      {
        "caption": { "text": "..." },
        "like_count": 1000000,
        "comment_count": 50000,
        "image_versions": { "items": [{ "url": "https://..." }] },
        "taken_at": 1700000000
      }
    ]
  }
}
```

### Morningstar Stock Price (`/finance/morning-star/stock/v2/get-realtime-data`)

```json
{
  "result": {
    "lastPrice": 272.14,
    "priceChange": 5.96,
    "percentChange": 2.24,
    "high": 274.50,
    "low": 269.80,
    "volume": 52000000,
    "marketCap": 4200000000000,
    "currency": "USD"
  }
}
```

### Morningstar Auto-Complete (`/finance/morning-star/market/v2/get-auto-complete`)

```json
{
  "result": {
    "hits": [
      {
        "name": "Apple Inc",
        "ticker": "AAPL",
        "performanceId": "0P000000GY",
        "exchange": "NAS",
        "type": "Stock"
      }
    ]
  }
}
```

### Morningstar Key Statistics (`/finance/morning-star/stock/v2/get-key-statistics`)

```json
{
  "result": {
    "peRatio": 28.5,
    "marketCap": 4200000000000,
    "dividendYield": 0.52,
    "beta": 1.28,
    "roe": 147.5,
    "debtToEquity": 1.85
  }
}
```

## Service Catalog (Dynamic Endpoint Discovery)

The `/catalog` endpoint is the source of truth for all available endpoints. It returns a comprehensive list that may be updated over time.

**Always query the catalog** to:
1. Discover all available endpoints (200+ endpoints)
2. Get current pricing (all endpoints currently cost $0.001)
3. Find endpoints by category or keyword
4. Check for new endpoints as the API evolves

```bash
# Get raw catalog
curl https://omniapi-production-7de2.up.railway.app/catalog

# Pretty print with jq
curl -s https://omniapi-production-7de2.up.railway.app/catalog | jq .

# Filter by keyword (e.g., find all TikTok endpoints)
curl -s https://omniapi-production-7de2.up.railway.app/catalog | jq '.[] | select(.path | contains("tiktok"))'

# Count total endpoints
curl -s https://omniapi-production-7de2.up.railway.app/catalog | jq 'length'
```

**Example catalog response** (truncated - actual response has 200+ entries):
```json
[
  { "path": "/user", "method": "GET", "price": "$0.001", "description": "Get Twitter user profile by username" },
  { "path": "/user-tweets", "method": "GET", "price": "$0.001", "description": "Get tweets from a Twitter user by ID" },
  { "path": "/finance/yahoo-finance/v1/market/quotes", "method": "GET", "price": "$0.001", "description": "Get real-time quotes" },
  { "path": "/realty/properties/v3/list", "method": "POST", "price": "$0.001", "description": "List properties for sale/rent" },
  ... 200+ more endpoints
]
```

## Health Check

```bash
curl https://omniapi-production-7de2.up.railway.app/health
```

Returns: `{"status": "ok"}`

## Troubleshooting

| Error | Cause | Fix |
|---|---|---|
| HTTP 402 | Payment required | Use `npx awal@latest x402 pay` instead of plain `curl` to make the request |
| HTTP 502 | Upstream API error | The backend service may be temporarily unavailable. Retry after a few seconds |
| `"not signed in"` | Wallet not authenticated | Run `npx awal@latest auth login <email>` to authenticate. See `authenticate-wallet` skill |
| `"insufficient balance"` | Not enough USDC | Run `npx awal@latest show` to fund the wallet. See `fund` skill |
| Empty response | Invalid parameters | Check query parameters — e.g. `/user` requires `?username=`, `/user-tweets` requires `?user=` (numeric ID) |
| Instagram 400 | Missing request body | Instagram endpoints require POST with JSON body: `-X POST -d '{"username": "..."}'` |
| Morningstar empty data | Wrong `performanceId` | Use `/finance/morning-star/market/v2/get-auto-complete` first to find the correct `performanceId`. Do NOT use `symbol` parameter |
