## A getting started guide of CoinGecko API

### Overview
This guide is an introduction to accessing cryptocurrency market data by using the CoinGecko API. We will focus on the `/coins/markets` endpoint specifically, which delivers comprehensive information of market for various cryptocurrencies. This endpoint is invaluable for developers who are building applications that require real-time historical cryptocurrency market data, which offers a robust foundation for various financial tools and analyses.

### Prerequisites
To follow, you need a web browser or tool capable of making HTTP requests like [Postman](https://www.postman.com/) or `cURL`.

### The (cross-platform) request
Send a GIT request to the following URL to retrieve market data for Bitcoin. This fetches the data for Bitcoin in USD. Here `vs_currency` parameter specifies the currency to compare against, and `ids` parameter filters for specific cryptocurrencies.

#### macOS/Linux (Bash)

```bash
curl -X GET "https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&ids=bitcoin"
```

#### Windows (PowerShell)

```powershell
curl.exe -Method GET "https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&ids=bitcoin"
```

### Response
You will receive a JSON array containing one or more cryptocurrency objects upon a successful request. The structure is designed for easy parsing and integration where each object will provide detailed market data,including pricing, market capitalization, and historical performance metrices.

![response image](https://github.com/Abhinay-Singh-1411/abhinay-tech-writing-portfolio/blob/main/coingecko_api_response.png)

### Tip

> For future queries and data lookups, always use the `id` field (e.g, `bitcoin`) rather than the `name` or `symbol` when integrating the API data in your application. Even if cryptocurrency's name or symbol changes, `id` will act as a stable and unique identifier that will ensure accuracy and consistency.


## Parameter Reference Table

| Field Name | Data Type | Description |
|---|---|---|
| `id` | String | Unique identifier for the cryptocurrency on CoinGecko. |
| `symbol` | String | Symbol of the cryptocurrency (e.g., `btc` for Bitcoin). |
| `name` | String | Full name of the cryptocurrency (e.g., `Bitcoin`). |
| `image` | String | Cryptocurrency's image/logo URL |
| `current_price` | Number | Current market price of the cryptocurrency. Can be integer or float. |
| `market_cap` | Number | Total market capitalization of the cryptocurrency. Can be integer or float. |
| `market_cap_rank` | Number | Current rank of the cryptocurrency by market capitalization. Can be integer or float. |
| `fully_diluted_valuation` | Number | Fully diluted valuation of the cryptocurrency. Can be integer or float. |
| `total_volume` | Number | Total trading volume of the cryptocurrency in the last 24 hours. Can be integer or float. |
| `high_24h` | Number | Highest price of the cryptocurrency in the last 24 hours. Can be integer or float. |
| `low_24h` | Number | Lowest price of the cryptocurrency in the last 24 hours. Can be integer or float. |
| `price_change_24h` | Number | Change in price of the cryptocurrency in the last 24 hours. Can be integer or float. |
| `price_change_percentage_24h` | Number | Percentage change in price of the cryptocurrency in the last 24 hours. Can be integer or float. |
| `market_cap_change_24h` | Number | Change in market capitalization of the cryptocurrency in the last 24 hours. Can be integer or float. |
| `market_cap_change_percentage_24h` | Number | Percentage change in market capitalization of the cryptocurrency in the last 24 hours. Can be integer or float. |
| `circulating_supply` | Number | Number of coins currently in circulation. Can be integer or float. |
| `total_supply` | Number | Total number of coins that have been created so far. Can be integer or float. |
| `max_supply` | Number | Maximum number of coins that will ever exist. Can be integer or float. |
| `ath` | Number | All-time high price of the cryptocurrency. Can be integer or float. |
| `ath_change_percentage` | Number | Percentage change from the all-time high price. Can be integer or float. |
| `ath_date` | String (date-time) | Date and time when the all-time high price was reached. |
| `atl` | Number | All-time low price of the cryptocurrency. Can be integer or float. |
| `atl_change_percentage` | Number | Percentage change from the all-time low price. Can be integer or float. |
| `atl_date` | String (date-time) | Date and time when the all-time low price was reached. |
| `roi` | Object | A container for showing return on investment data, fields for times, currency, and percentage. (Note: It will return null if no ROI data is available for the asset). |
| `last_updated` | String (date-time) | Timestamp of the last update for this cryptocurrency's data. |

## Troubleshooting PowerShell Errors

If you encounter a `Cannot bind parameter 'Headers'` error in Windows PowerShell, it is likely due to an alias conflict with the `Invoke-WebRequest` command. PowerShell uses `curl` as an alias for `Invoke-WebRequest`, which has different parameter expectations than the native `curl` binary.

**Solution:** Use `curl.exe` instead of `curl` to ensure you are calling the native binary directly and avoid the alias conflict. For example:

```powershell
curl.exe -Method GET "https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&ids=bitcoin"
```
