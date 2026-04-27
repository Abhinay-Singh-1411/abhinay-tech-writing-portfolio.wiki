## Getting Started with the CoinGecko Markets API

### Overview
This guide provides a quick introduction to accessing cryptocurrency market data using the CoinGecko API. Specifically, we will focus on the `/coins/markets` endpoint, which delivers comprehensive market information for various cryptocurrencies. This endpoint is invaluable for developers building applications that require real-time and historical cryptocurrency market data, offering a robust foundation for various financial tools and analyses.

### Prerequisites
To follow this guide, you need a web browser or a tool capable of making HTTP requests, such as [Postman](https://www.postman.com/) or `cURL`.

### The Request (Cross-Platform)
To retrieve market data for Bitcoin, send a GET request to the following URL. This example fetches data for Bitcoin in USD. The `vs_currency` parameter specifies the currency to compare against, and the `ids` parameter filters for specific cryptocurrencies.

#### macOS/Linux (Bash)

```bash
curl -X GET "https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&ids=bitcoin"
```

#### Windows (PowerShell)

```powershell
curl.exe -Method GET "https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&ids=bitcoin"
```

### The Response
Upon a successful request, you will receive a JSON array containing one or more cryptocurrency objects. Each object provides detailed market data, including pricing, market capitalization, and historical performance metrics. The response structure is designed for easy parsing and integration into your applications.

### Success Tip

> When integrating CoinGecko API data into your applications, always use the `id` field (e.g., `"bitcoin"`) for future queries and data lookups rather than the `name` or `symbol`. The `id` is a stable and unique identifier, ensuring accuracy and consistency even if a cryptocurrency's name or symbol changes.

## Parameter Reference Table

| Field Name | Data Type | Description |
|---|---|---|
| `id` | String | The unique identifier for the cryptocurrency on CoinGecko. |
| `symbol` | String | The symbol of the cryptocurrency (e.g., `btc` for Bitcoin). |
| `name` | String | The full name of the cryptocurrency (e.g., `Bitcoin`). |
| `image` | String | A URL to the cryptocurrency's image/logo. |
| `current_price` | Number | The current market price of the cryptocurrency. Can be integer or float. |
| `market_cap` | Number | The total market capitalization of the cryptocurrency. Can be integer or float. |
| `market_cap_rank` | Number | The current rank of the cryptocurrency by market capitalization. Can be integer or float. |
| `fully_diluted_valuation` | Number | The fully diluted valuation of the cryptocurrency. Can be integer or float. |
| `total_volume` | Number | The total trading volume of the cryptocurrency in the last 24 hours. Can be integer or float. |
| `high_24h` | Number | The highest price of the cryptocurrency in the last 24 hours. Can be integer or float. |
| `low_24h` | Number | The lowest price of the cryptocurrency in the last 24 hours. Can be integer or float. |
| `price_change_24h` | Number | The change in price of the cryptocurrency in the last 24 hours. Can be integer or float. |
| `price_change_percentage_24h` | Number | The percentage change in price of the cryptocurrency in the last 24 hours. Can be integer or float. |
| `market_cap_change_24h` | Number | The change in market capitalization of the cryptocurrency in the last 24 hours. Can be integer or float. |
| `market_cap_change_percentage_24h` | Number | The percentage change in market capitalization of the cryptocurrency in the last 24 hours. Can be integer or float. |
| `circulating_supply` | Number | The number of coins currently in circulation. Can be integer or float. |
| `total_supply` | Number | The total number of coins that have been created so far. Can be integer or float. |
| `max_supply` | Number | The maximum number of coins that will ever exist. Can be integer or float. |
| `ath` | Number | The all-time high price of the cryptocurrency. Can be integer or float. |
| `ath_change_percentage` | Number | The percentage change from the all-time high price. Can be integer or float. |
| `ath_date` | String (date-time) | The date and time when the all-time high price was reached. |
| `atl` | Number | The all-time low price of the cryptocurrency. Can be integer or float. |
| `atl_change_percentage` | Number | The percentage change from the all-time low price. Can be integer or float. |
| `atl_date` | String (date-time) | The date and time when the all-time low price was reached. |
| `roi` | Object | A container for Return on Investment data, including fields for times, currency, and percentage. (Note: Returns null if no ROI data is available for the asset). |
| `last_updated` | String (date-time) | The timestamp of the last update for this cryptocurrency's data. |

## Troubleshooting PowerShell Errors

If you encounter a `Cannot bind parameter 'Headers'` error in Windows PowerShell, it is likely due to an alias conflict with the `Invoke-WebRequest` command. PowerShell uses `curl` as an alias for `Invoke-WebRequest`, which has different parameter expectations than the native `curl` binary.

**Solution:** Use `curl.exe` instead of `curl` to ensure you are calling the native binary directly and avoid the alias conflict. For example:

```powershell
curl.exe -Method GET "https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&ids=bitcoin"
```
