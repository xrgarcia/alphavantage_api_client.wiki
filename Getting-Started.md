# Our Mission

Simple python wrapper around [alpha vantage api](https://www.alphavantage.co/documentation/). This library normalizes responses so you have consistency across end points. We also provides direct access to each end point if that is needed. You can turn on debugging to log your responses so they are easily accessible.

- You can find alpha vantage here: https://www.alphavantage.co/
- See the alpha vantage api documentation: https://www.alphavantage.co/documentation/
- Get your free api key here: https://www.alphavantage.co/support/#api-key

**NOTE: Free API keys have a limit of 5 calls per min and max of 500 calls per day.  The client provides a simple cache
and retry once option to get the most out of your free account.**


# How to Install

```
pip install alphavantage_api_client
```

# Object Model

# Specifying API Key
There are 3 ways you include your API Key:
1. Within each request
2. Within the Client
```
from alphavantage_api_client import AlphavantageClient

client = AlphavantageClient().with_api_key("[your api key here]")
event = {
   "symbol": "ibm",
   "interval": "5min"
}
global_quote = client.get_global_quote(event)
assert global_quote.success, "Success field is missing or False"
assert not global_quote.limit_reached, "Limit reached is true but not hitting API"
assert global_quote.symbol == event["symbol"], "Symbol from results don't match event"
assert "meta_data" not in global_quote, "Metadata should not be present since it's not in the api"
assert len(global_quote.data) > 0, "Data field is zero or not present"

print(f"Response data {global_quote.json()}")
```
2. Within a system environment variable
3. Within an ini file

# Obtain Stock Price

# Obtain Accounting Reports (Cash Flow, Balance Sheet, Income and Earnings Statements)

