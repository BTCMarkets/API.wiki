## Withdraw (Crypto currencies)
path: /fundtransfer/withdrawCrypto

http post

Please note that currently this call does not return the tx id of the withdrawal as this is just the submission of the request. The actual withdraw process is executed in a separate job.

Example: Withdraw 0.1 Bitcoin to 1EJKj147QmEzywLnLpuxSr6SoPr1p62VBX

sample request:
```json
{"amount":10000000,"address":"1EJKj147QmEzywLnLpuxSr6SoPr1p62VBX","currency":"BTC"}
```

sample success response:
```json
{"success":true,"errorCode":null,"errorMessage":null,"status":"Pending Authorization"}
```


## Withdraw (AUD)
path: /fundtransfer/withdrawEFT

http post

Please note that currently this call does not return the tx id of the withdrawal as this is just the submission of the request. The actual withdraw process is executed in a separate job.

Example: Withdraw $1000 to your ABC bank account

sample request:
```json
{"accountName":"John Smith","accountNumber":"12345678","bankName":"ABC Bank","bsbNumber":"123456","amount":100000000000,"currency":"AUD"}
```

sample success response:
```json
{"success":true,"errorCode":null,"errorMessage":null,"status":"Pending Authorization"}
```

