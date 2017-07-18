
## Are there any restrictions on API calls?
Users can call any public or private APIs and below limits are enforced. We may decide to change those limits or add new ones depending on usage patterns and traffic.  
 
`/order/create`
maximum 45 calls per 10 seconds 

`/order/history `
maximum 5 calls per 10 seconds 


`/order/trade/history `
maximum 5 calls per 10 seconds 

## Why Do I Get a Cloudflare Message When Attempting To Access the API?

Make sure you have a valid user agent set in your code.