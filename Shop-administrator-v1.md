### UpdateOrderStatus
Possible only for orders with status 'in_process'

|Method | Address|
|---|---|
|PUT|/api/v1/points/admin/:admin_token/orders/:order_id/:action|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|admin_token|String|true|Token of an administrator|
|order_id|Integer|true|Id of an order|
|action|String|true|Can be 'approve' or 'reject'|

Response:
```
{
    "status": "ok",
    "result": {
      id: 1
    }
  }
```