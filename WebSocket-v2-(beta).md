WebSocket feed provides real-time market data covering orderbook updates, order life cycle and trades. 

### Overview
In order to start receiving real time messages, a connection needs to be made followed by a message to `subscribe` to channels and also marketIds you are interested. 
  
The base url for WebSocket v2 is the same as v1: `https://socket.btcmarkets.net`

### Channels 
`tick`, `trade`, `orderbook`, `orderChange`, `fundChange`, `heartbeat`


### MarketIds
all active markets as per below:
https://api.btcm.ngin.io/v2/market/active  

marketId format: `BTC-AUD`, `XRP-BTC`, etc. 


### tick events

sample event:

```javscript
{ marketId: 'BTC-AUD',
  timestamp: '2019-04-08T18:56:17.405Z',
  bestBid: '7309.12',
  bestAsk: '7326.88',
  lastPrice: '7316.81',
  volume24h: '299.12936654',
  messageType: 'tick' 
}
```
Note: `messageType` is available in all messages and indicates what type of data to expect from the message.  

### trade events
In order to receive `trade` events please add `trade` to the list of channels when subscribing. 

sample event:

```javscript
{ marketId: 'BTC-AUD',
  timestamp: '2019-04-08T20:54:27.632Z',
  tradeId: 3153171493,
  price: '7370.11',
  volume: '0.10901605',
  messageType: 'trade' 
}
```

### orderbook events
In order to receive `orderbook` events please add `orderbook` to the list of channels when subscribing. 



### Sample code (javascript) 

Below sample code connects to `tick` channel. The same code can be used to subscribe to other public channels including heartbeat. 


```javascript
var socket = require('socket.io-client')(`https://socket.btcmarkets.net`, {
    secure: true,
    transports: ['websocket'],
    upgrade: false,
    path: '/v2'
});

var request = {
    marketIds:['BTC-AUD'],
    channels: ['tick', 'heartbeat']
}

socket.on('connect', function(){
    socket.emit('subscribe', request);
});

socket.on('error', function(err){
    console.log(err);
});

socket.on('message', function(data){
    console.log(data);
});

```

### Authenticated events
Receiving events about life cycle of your orders require sending authentication information when subscribing to events. The authentication is similar to public API authentication using your API key and secret. 

Below is sample node.js code with authentication:

```javascript
var crypto = require('crypto');
var buffer = require("buffer");

const key = 'your api key';
const secret = 'your api key secret';

var socket = require('socket.io-client')('https://socket.btcmarkets.net', {
    secure: true,
    transports: ['websocket'],
    upgrade: false,
    path: '/v2'
});

const now = Date.now();
const strToSign =  "/users/self/subscribe" + "\n" + now;
const signature = signMessage(secret, strToSign);

var request = {
    marketIds:['BTC-AUD'],
    channels: ['orderChange', 'heartbeat'],
    key: key,
    signature: signature,
    timestamp: now 
}

socket.on('connect', function(){
    socket.emit('subscribe', request);
});

socket.on('message', function(data){
    console.log(data);
});

function signMessage(secret, message) {
    var key = Buffer(secret, 'base64');
    var hmac = crypto.createHmac('sha512', key);
    var signature = hmac.update(message).digest('base64');
    return signature;
}
 
```

### orderChange events:

Below are events that are published for order life cycle: 

* Placed

``` javascript 
{ orderId: 79003,
  type: 'Limit',
  openVolume: '1',
  status: 'Placed',
  triggerStatus: '',
  timestamp: '2019-04-08T20:41:19.339Z',
  messageType: 'orderChange' 
}
```

* Fully Matched

```javscript 
{ orderId: 79033,
  type: 'Limit',
  openVolume: '0',
  status: 'Fully Matched',
  triggerStatus: '',
  timestamp: '2019-04-08T20:50:39.658Z',
  messageType: 'orderChange' 
}
``` 

* Cancelled
```javscript 
{ orderId: 79003,
  type: 'Limit',
  openVolume: '1',
  status: 'Cancelled',
  triggerStatus: '',
  timestamp: '2019-04-08T20:41:41.857Z',
  messageType: 'orderChange' 
}
```

* Partially Matched
```javscript 
{ orderId: 79003,
  type: 'Limit',
  openVolume: '1',
  status: 'Partially Matched',
  triggerStatus: '',
  timestamp: '2019-04-08T20:41:41.857Z',
  messageType: 'orderChange' 
}
```

* Triggered
This event is published when `Stop` or `Stop Limit` orders are triggered.

```javscript 
{ orderId: 7903,
  type: 'Limit',
  openVolume: '1.2',
  status: 'Placed',
  triggerStatus: 'Triggered',
  timestamp: '2019-04-08T20:41:41.857Z',
  messageType: 'orderChange' 
}
```

### heartbeat event 



### error handling 


### demo clients

* Java: `https://github.com/ngin-io/websocket-client-java`
* Javascript: `https://github.com/ngin-io/websocket-client-node`


### socket.io
For ease of use and compatibility, we recommend using socket.io client libraries when integrating this WebSocket feed. Please refer to socket.io documentation for implementations in your preferred language:  `https://socket.io/docs` 





