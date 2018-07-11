Some of the v2 API endpoints will return paginated data.

```
{ success: true,
  errorCode: null,
  errorMessage: null,
  trades: 
   [ { id: 698080,
       creationTime: 1516140997301,
       description: null,
       price: 1200000000,
       volume: 5000000,
       side: 'Ask',
       fee: 509999,
       orderId: 698068 },
     { id: 698065,
       creationTime: 1516140900487,
       description: null,
       price: 1300000000,
       volume: 20000000,
       side: 'Bid',
       fee: 2209997,
       orderId: 698052 } ],
  paging: 
   { newer: '/v2/order/trade/history/ETH/AUD?limit=10&since=698080&indexForward=true',
     older: '/v2/order/trade/history/ETH/AUD?limit=10&since=698065&indexForward=false' } }
```
To retrieve the paginated data in either direction, simply use the URIs that are provided as the URI for your next request. Authentication will still be needed for private APIs.