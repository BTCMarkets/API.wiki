Trade API covers all order placement and trade management.

## Create an order
path: /order/create

http post

Please note that the clientRequestId is not currently used but must be specified. Any string is valid.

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

## Cancel an order
path: /order/cancel

http post

sample request:

```json
{"orderIds":[6840125478]}
```

sample response:
```json
{"success":true,"errorCode":null,"errorMessage":null,"responses":[{"success":false,"errorCode":3,"errorMessage":"order does not exist.","id":6840125478}]}
```

## Order history
path: /order/history

http post

since parameter for this api method is is the order id. 

sample request:

```json
{"currency":"AUD","instrument":"BTC","limit":10,"since":33434568724}
```

sample response:

```json
{"success":true,"errorCode":null,"errorMessage":null,"orders":[{"id":1003245675,"currency":"AUD","instrument":"BTC","orderSide":"Bid","ordertype":"Limit","creationTime":1378862733366,"status":"Placed","errorMessage":null,"price":13000000000,"volume":10000000,"openVolume":10000000,"clientRequestId":null,"trades":[]},{"id":4345675,"currency":"AUD","instrument":"BTC","orderSide":"Ask","ordertype":"Limit","creationTime":1378636912705,"status":"Fully Matched","errorMessage":null,"price":13000000000,"volume":10000000,"openVolume":0,"clientRequestId":null,"trades":[{"id":5345677,"creationTime":1378636913151,"description":null,"price":13000000000,"volume":10000000,"fee":100000}]}]}
```

## Open Orders
path: /order/open

http post

This is similar to the order history request and response. The only difference is that this method only returns open orders. 


## Trade History
path: /order/trade/history

http post

since parameter for this api method is is the trade id. 

sample request:

```json
{"currency":"AUD","instrument":"BTC","limit":10,"since":33434568724}
```


## Create Batch orders

http post

path: /order/createBatch
coming soon...


## Order detail
path: /order/detail

http post

sample request:

```json
{"orderIds":[6840125478]}
```



