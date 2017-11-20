
## Are there any restrictions on API calls?
Users can call any public or private APIs and below limits are enforced. For private APIs the limit is based on API key and for public APIs the limit is based on the IP address. 

We may decide to change those limits or add new ones depending on usage patterns and traffic.  

### Default limit: 25 calls per 10 seconds 
 
* `/order/open`
* `/order/cancel`
* `/order/detail`
* `/account/balance`

* `/market/{instrument}/{currency}/tick`
* `/market/{instrument}/{currency}/orderbook`
* `/market/{instrument}/{currency}/trades`

### Lower limit: 10 calls per 10 seconds 

* `/order/create`
* `/order/history`
* `/order/trade/history`
* `/account/tradingfee`
* `/fundtransfer/withdrawEFT`
* `/fundtransfer/withdrawCrypto`


In case if your application is calling above APIs with higher rate then you will receive the following error message: 

`Throttle limit exceeded.`

If you have specific requirements please contact our support desk. 

## Why Do I Get a Cloudflare Message When Attempting To Access the API?

Make sure you have a valid user agent set in your code.