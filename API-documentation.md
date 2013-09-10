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

In this example the parameters used to calculate the signature are:

1- URI

``
/order/history
``

2- current timestamp in milliseconds
``
1378818710123
``

2- Request body
```json
{"currency":"AUD", "instrument":"BTC", "limit":"10"}
```

The string to sing is:

``
'/order/history' + '\n' + '1378818710123' + '\n' + '{"currency":"AUD", "instrument":"BTC", "limit":"10"}'
``
 
Use HmacSHA512 algorithm in order to sign above string with your API private key which results in the following signature:
'JYInIvKykaa2niikf+2TjkrYuTeo8hnO6swqGWpPgev/T96u436AlmoYo5Ym2sJoD6x2ExTIT2Xgq92Wfu3HvA=='

Now we are ready to build a http request with all the headers and parameters required.
``
* "Accept": "*/*"
* "Accept-Charset": "UTF-8"
* "Content-Type": "application/json"
* "apikey": <your API key>
* "timestamp": <timestamp used in above process to create the signature>
* "signature": "JYInIvKykaa2niikf+2TjkrYuTeo8hnO6swqGWpPgev/T96u436AlmoYo5Ym2sJoD6x2ExTIT2Xgq92Wfu3HvA=="
``

