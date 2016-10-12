## API Overview
BTC Markets provides a simple REST API which allows for integration of business applications, payment systems, trading engines, mobile apps, etc.  

All requests use the "application/json" content type and must use https. 

Unless specified all API methods use http POST.

The base url for the API is: https://api.btcmarkets.net

If you have any feedback on the API please post a question in our support center.


## Getting started
Before using API please take some time to understand the authentication mechanism built into the API.  Some parts of the API require authentication and in those cases you will be required to register with BTC Markets and then generate a set of API keys.

## Why Do I Get a Cloudflare Message When Attempting To Access the API?
Make sure you have a valid user agent set in your code.

## Why Do I Get "authentication failed" Message?
Please check the list below as failing to meet any one of those requirements can cause this error.
* Secret key must be encoded to base64
* Confirm public key and secret are correct by logging into your account and confirming the values are correct.
* Timestamp/nonce is in milliseconds and therefore must be 13 digits long.
* The computer executing your code should have it's time synced to a NTP (Network time protocol) server to ensure it doesn't fall out of sync with the API server. A variance of 30 seconds will cause the request to fail.
* The order of post variables is important and must be exact otherwise an invalid HMAC will be created.