## API Overview
BTC Markets provides a simple REST API which allows for integration of business applications, payment systems, trading engines, mobile apps, etc.  

All requests use the "application/json" content type and must use HTTPS. 

If you have any feedback on the API please post a question in our support center.



## Getting started
Before using API please take some time to understand the authentication mechanism built into the API.  Also, please ensure to register with BTC Markets website and generate API key and API private keys for the purpose of authentication. 


## Authentication 

To authenticate a request, you will need to build a string which includes several elements of the http request. You will then use your private API key to calculate a HMAC of that string. 

This will generate a signature string which needs to be added as a parameter of the request by using the syntax described in the following sections. 


### Timestamp/nonce
A valid client timestamp must be used for authenticated requests. the timestamp included with an authenticated request must be within +/- 30 seconds of the server timestamp at the time when the request is received. Failing to submit a timestamp will result in Authentication fail response. 

The intention of these restrictions is to limit the possibility that intercepted requests could be replayed by an adversary.  


### Authentication example
Below is an example of creating signature for order/history API. 

In this example the request body is:

```json
{"currency":"AUD", "instrument":"BTC", "limit":"10"}
```




