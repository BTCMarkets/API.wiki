Trade API covers all order placement and trade management.

## create an order
path: /order/create

sample request:
```json
{"currency":"AUD","instrument":"BTC","price":13000000000,"volume":10000000,"orderSide":"Bid","ordertype":"Limit","clientRequestId":"abc-cdf-1000"}
```

sample success response:
```json
{"success":true,"errorCode":null,"errorMessage":null,"id":100,"clientRequestId":"abc-cdf-1000"}
```

sample error response

```json
{"success":false,"errorCode":3,"errorMessage":"Invalid argument.","id":0,"clientRequestId":"abc-cdf-1000"}
```

## cancel an order
path: /order/cancel


sample request:

```json
{"orderIds":[6840125478]}
```

sample response:
```json
{"success":true,"errorCode":null,"errorMessage":null,"responses":[{"success":false,"errorCode":3,"errorMessage":"order does not exist.","id":6840125478}]}
```






