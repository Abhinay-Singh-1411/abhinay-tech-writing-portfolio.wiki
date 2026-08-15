## Getting started with the CoinGecko API

### Overview

This guide covers the `/coins/markets` endpoint, which returns market data for cryptocurrencies: price, market cap, volume, supply, and more. It's useful for any application that needs current or historical crypto pricing data.

### Prerequisites

A web browser or an HTTP client such as [[Postman](https://www.postman.com/)](https://www.postman.com/) or `cURL`.

### Making the request

Send a GET request to the URL below to fetch Bitcoin's market data in USD. The `vs_currency` parameter sets the currency to compare against, and `ids` filters for specific coins.

#### macOS/Linux (Bash)

```bash
curl -X GET "https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&ids=bitcoin"
```

#### Windows (PowerShell)

```powershell
curl.exe -Method GET "https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&ids=bitcoin"
```

### Response

A successful request returns a JSON array, with one object per cryptocurrency. Each object includes fields for pricing, market cap, and historical performance.

![response image](https://github.com/Abhinay-Singh-1411/abhinay-tech-writing-portfolio/blob/main/coingecko_api_response.png)

### Tip

> Use the `id` field (for example, `bitcoin`) to look up or store a cryptocurrency, not the `name` or `symbol`. A coin's name or symbol can change; its `id` doesn't.

## Parameter reference

| Field name | Data type | Description |
|---|---|---|
| `id` | String | Unique identifier for the cryptocurrency on CoinGecko. |
| `symbol` | String | Symbol of the cryptocurrency (e.g., `btc` for Bitcoin). |
| `name` | String | Full name of the cryptocurrency (e.g., `Bitcoin`). |
| `image` | String | URL of the cryptocurrency's image or logo. |
| `current_price` | Number | Current market price. |
| `market_cap` | Number | Total market capitalization. |
| `market_cap_rank` | Number | Rank by market capitalization. |
| `fully_diluted_valuation` | Number | Fully diluted valuation. |
| `total_volume` | Number | Trading volume over the last 24 hours. |
| `high_24h` | Number | Highest price over the last 24 hours. |
| `low_24h` | Number | Lowest price over the last 24 hours. |
| `price_change_24h` | Number | Price change over the last 24 hours. |
| `price_change_percentage_24h` | Number | Percentage price change over the last 24 hours. |
| `market_cap_change_24h` | Number | Market cap change over the last 24 hours. |
| `market_cap_change_percentage_24h` | Number | Percentage market cap change over the last 24 hours. |
| `circulating_supply` | Number | Coins currently in circulation. |
| `total_supply` | Number | Total coins created so far. |
| `max_supply` | Number | Maximum number of coins that will ever exist. |
| `ath` | Number | All-time high price. |
| `ath_change_percentage` | Number | Percentage change from the all-time high. |
| `ath_date` | String (date-time) | Date and time of the all-time high. |
| `atl` | Number | All-time low price. |
| `atl_change_percentage` | Number | Percentage change from the all-time low. |
| `atl_date` | String (date-time) | Date and time of the all-time low. |
| `roi` | Object | Return-on-investment data (time period, currency, percentage). `null` if unavailable for the asset. |
| `last_updated` | String (date-time) | Timestamp of the last update. |

*All numeric fields can be returned as either an integer or a float.*

## Troubleshooting: PowerShell "Cannot bind parameter 'Headers'" error

PowerShell aliases `curl` to `Invoke-WebRequest`, which takes different parameters than the native `curl` binary. If you hit this error, call `curl.exe` instead of `curl` to bypass the alias:

```powershell
curl.exe -Method GET "https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&ids=bitcoin"
```