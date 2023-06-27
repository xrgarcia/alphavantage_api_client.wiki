## Caching

The benefit of enabling caching, it will reduce the number of calls against your free account. At present your free account only allows 5 calls per minute. 

The ```AlphavantageClient``` uses an In-Memory Caching mechanism uses the parameters (i.e. symbol, function, interval, format, etc) you provide as a key into a dictionary. If you have already requested data with those attributes then it will simply return it from the cache. The cache will continue to grow until you call the ```client.clear_cache()```.  Here is a full example

```
from alphavantage_api_client import AlphavantageClient, GlobalQuote

def sample_retry_when_limit_reached():
    client = AlphavantageClient().use_simple_cache().should_retry_once()
    symbols = ["TSLA", "F", "C", "WFC", "ZIM", "PXD", "PXD", "POOL", "INTC", "INTU"]  # more than 5 calls so should fail
    for symbol in symbols:
        event = {
            "symbol": symbol
        }
        global_quote = client.get_global_quote(event)
        if not global_quote.success:
            raise ValueError(f"{global_quote.error_message}")

        if global_quote.limit_reached:
            raise ValueError(f"{global_quote.error_message}")
        print(f"symbol: {global_quote.symbol}, Price: {global_quote.get_price()}, success {global_quote.success}")

    client.clear_cache()  # when you are done making calls, clear cache
if __name__ == "__main__":
    sample_ticker_usage()

```