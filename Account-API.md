Covers all account related methods.

## Number Conversion
The numbers provided in the response for price and volume have been converted to an integer format. The conversion is 100000000, or 1E8. 

## Get account balance

This method returns list of account balances per currency.

path: /account/balance

accepts http GET only

sample response 
```json
[{"balance":1000000000,"pendingFunds":0,"currency":"AUD"},{"balance":1000000000,"pendingFunds":0,"currency":"BTC"},{"balance":1000000000,"pendingFunds":0,"currency":"LTC"}]
```

Note: When building string to sign for authentication, do not add post data.

## Get trading fee

This method returns the current trading fee for the user account for the given trading pair.

path: /account/{instrument}/{currency}/tradingfee

accepts http GET only