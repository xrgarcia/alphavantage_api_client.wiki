## Global Quote

A lightweight alternative to the time series APIs, this service returns the latest price and volume information for a ticker of your choice. 

```
from alphavantage_api_client import AlphavantageClient, GlobalQuote

client = AlphavantageClient()
    event = {
        "symbol": "TSLA"
    }
    global_quote = client.get_global_quote(event)
    if not global_quote.success:
        raise ValueError(f"{global_quote.error_message}")
    print(global_quote.json())  # convenience method that will convert to json
    print(f"stock price: ${global_quote.get_price()}")  # convenience method to get stock price
    print(f"trade volume: {global_quote.get_volume()}")  # convenience method to get volume
    print(f"low price: ${global_quote.get_low_price()}")  # convenience method to get low price for the day
```


## Intraday Quote

This API returns intraday time series of the equity specified, covering extended trading hours where applicable (e.g., 4:00am to 8:00pm Eastern Time for the US market). The intraday data is derived from the Securities Information Processor (SIP) market-aggregated data. You can query both raw (as-traded) and split/dividend-adjusted intraday data from this endpoint.

```
from alphavantage_api_client import AlphavantageClient, Quote

 client = AlphavantageClient()
    event = {
        "symbol": "TSLA"
    }
    quote = client.get_intraday_quote(event)
    print(quote.json())
    print(f"success: {quote.success}") # injected by this library to show success
    print(quote.data) # all data from alpha vantage
    print(quote.get_most_recent_value()) # most recent quote
    print(quote.get_oldest_value()) # get the oldest quote
```