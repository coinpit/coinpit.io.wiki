{anchor:Order API}
## Order API: Sample JSON Request:
```JSON
{  
   "method":"GET",
   "uri":"/api/order?instrument=BTC1",
   "nonce":1480957451447
}
```

## Order API: Sample JSON Response:
```JSON
[  
   {  
      "uuid":"7cf5d9a0-bb0b-11e6-ad8c-feca0c133dfb",
      "userid":"mqJ36LnDCjRavP1wwsieBTxHAb9R5grwsy",
      "side":"buy",
      "quantity":1,
      "filled":0,
      "cancelled":0,
      "price":752.1,
      "averagePrice":0,
      "entryTime":1480956869690928,
      "eventTime":1480956869690928,
      "status":"open",
      "entryOrder":{  

      },
      "orderType":"LMT",
      "stopPrice":2.8,
      "targetPrice":"NONE",
      "clientid":"7bdfd5c0-bb0b-11e6-91e6-571f03ad5182",
      "instrument":"BTC1",
      "commission":10000,
      "reward":-2500,
      "cushion":1,
      "reservedTicks":2,
      "crossMargin":false
   },
   {  
      "uuid":"6cc52580-bb0c-11e6-b831-df21626bb966",
      "userid":"mqJ36LnDCjRavP1wwsieBTxHAb9R5grwsy",
      "side":"buy",
      "quantity":3,
      "filled":0,
      "cancelled":0,
      "price":752.2,
      "averagePrice":0,
      "entryTime":1480957272024245,
      "eventTime":1480957272024245,
      "status":"open",
      "entryOrder":{  

      },
      "orderType":"LMT",
      "stopPrice":2.8,
      "targetPrice":"NONE",
      "clientid":"6badc210-bb0c-11e6-b1b0-31a3e9373a6c",
      "instrument":"BTC1",
      "commission":10000,
      "reward":-2500,
      "cushion":1,
      "reservedTicks":2,
      "crossMargin":false
   }
]
```