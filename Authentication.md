To authenticate a request, you will need to build a string which includes several elements of the http request. You will then use your private API key to calculate a HMAC of that string. 

This will generate a signature string which needs to be added as a parameter of the request by using the syntax described in the following sections. 


### Timestamp/nonce
A valid client timestamp must be used for authenticated requests. the timestamp included with an authenticated request must be within +/- 30 seconds of the server timestamp at the time when the request is received. Failing to submit a timestamp will result in authentication fail response. Please ensure the computer executing your code has it's time synced to a NTP (Network time protocol) server to ensure it doesn't fall out of sync with the API server.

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
{"currency":"AUD","instrument":"BTC","limit":10,"since":0}
```

The string to sign is:

``
'/order/history' + '\n' + '1378818710123' + '\n' + '{"currency":"AUD","instrument":"BTC","limit":10,"since":0}'
``
 
Note: if creating a signature for http GET method then post data will be null and therefore no need to add it to this string. 

Use HmacSHA512 algorithm in order to sign above string with your API private key which results in the following signature: (sample signature format only)
'bEDtDJnW0y/Ll4YZitxb+D5sTNnEpQKH67EJRCmQCqN9cvGiB8+IHzB7HjsOs3mSlxLmu4aiPDRpe9anuWzylw=='


Now we are ready to build a http request with all the headers and parameters required.


* "Accept": "application/json"
* "Accept-Charset": "UTF-8"
* "Content-Type": "application/json"
* "apikey": "your API key"
* "timestamp": "timestamp used in above process to create the signature"
* "signature": "bEDtDJnW0y/Ll4YZitxb+D5sTNnEpQKH67EJRCmQCqN9cvGiB8+IHzB7HjsOs3mSlxLmu4aiPDRpe9anuWzylw=="

## Why Do I Get "authentication failed" Message?
Please check the list below as failing to meet any one of those requirements can cause this error.
* Secret key must be encoded to base64
* Confirm public key and secret are correct by logging into your account and confirming the values are correct.
* Timestamp/nonce is in milliseconds and therefore must be 13 digits long.
* The computer executing your code should have it's time synced to a NTP (Network time protocol) server to ensure it doesn't fall out of sync with the API server. A variance of 30 seconds will cause the request to fail.
* The order of post variables is important and must be exact otherwise an invalid HMAC will be created.
* For POST requests including price or volume, numbers must be in the appropriate integer format using the 100000000 or 1E8 conversion factor.



