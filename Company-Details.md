## Company Overview

This API returns the company information, financial ratios, and other key metrics for the equity specified. Data is generally refreshed on the same day a company reports its latest earnings and financials. 

```
from alphavantage_api_client import AlphavantageClient, CompanyOverview

def sample_company_overview():
    client = AlphavantageClient()
    event = {
        "symbol" : "TSLA"
    }
    company_overview = client.get_company_overview(event)
    print(f"description: {company_overview.description}")
    print(f"name: {company_overview.name}")
    print(f" pe_ratio: {company_overview.pe_ratio}")
    print(f"shares_outstanding: {company_overview.shares_outstanding}")
    print(f"dividend_ratio: {company_overview.dividend_date}")
    print(f"dividend_yield: {company_overview.dividend_yield}")
    print(f"price_to_book_ratio: {company_overview.price_to_book_ratio}")
    # and more!
    
if __name__ == "__main__":
    sample_company_overview()
```
_Event Params_

❚ Required: symbol

The symbol of the ticker of your choice. For example: symbol=IBM.


## Balance Sheet

## Income Statement

## Earnings Statement

## Cash Flow Statement