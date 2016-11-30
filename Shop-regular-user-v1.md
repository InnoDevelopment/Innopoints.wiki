### CreateOrder
In case of joint purchase items array has to contain only one item. Also contributors array has to contain at least two people and one of them has to be the author of the order.
In case of not joint purchase contributors field equals null.

|Method|Address|
|---|---|
|POST|/api/v1/points/accounts/:user_token/orders|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|user_token|String|true|Authorization token of the account|

Body parameters:
```
{
  order: {
    is_joint_purchase: true/false,
    items: [
      {
        id: 1,
        amount: 2
      },
      {
        ..
      }
    ],
    contributors: [
      {
        id: 1,
        points_amount: 100 // Has to be positive number
      },
      {
        ...
      }
    ]
  }
}
```
Response:
``` 
{
  result: {
    id: 1 
  },
  status: 'ok'
}
```

### UpdateContributorDecision
Possible only for orders with status 'waiting_to_process'.

|Method | Address|
|---|---|
|POST|/api/v1/points/accounts/:user_token/orders/:order_id/contributors/:action|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|user_token|String|true|Authorization token of the account|
|order_id|Integer|true|Id of an order|
|action|String|true|Can be 'agree' or 'disagree'|

Response:
```
{
  status: 'ok',
  result: {
    description: 'Order was updated'
  }
}
```

### GetOrder

|Method | Address|
|---|---|
|GET|/api/v1/points/accounts/:user_token/orders/:order_id|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|user_token|String|true|Authorization token of the account|
|order_id|Integer|true|Id of an order|

Response:
```
{
  "status": "ok",
  "result": {
    "id": 2,
    "status": "in_process",
    "creation_date": 1476887949,
    "is_joint_purchase": false,
    "total_price": 900,
    "items": [
      {
        "id": 1,
        "title": "Polo shirt",
        "amount": 1,
        "category": {
          "id": 1,
          "title": "Clothes"
        },
        "price": 900,
        "properties": {
          "Size": "S",
          "Colour": "Black"
        }
      }
    ],
    "author": {
        "id": "57c197fc636b0300057ddad2",
        "username": "uis username"
    }
  }
}
```

### DeleteOrder
Possible only for 'in_process' and 'waiting_to_process' orders.

|Method | Address|
|---|---|
|DELETE|/api/v1/points/accounts/:user_token/orders/:order_id|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|user_token|String|true|Authorization token of the account|
|order_id|Integer|true|Id of an order|

Response:
```
{
  status: 'ok',
  result: {
    description: 'Order was deleted'
  }
}

```

### GetListOfOrdersWithStatus

|Method | Address|
|---|---|
|GET|/api/v1/points/accounts/:user_token/orders/:status|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|user_token|String|true|Authorization token of the account|
|status|String|true|Can be 'in_process', 'approved', 'rejected', 'waiting_to_process'|

Response:
```
{
  "status": "ok",
  "result": [
    {
      "id": 2,
      "author": {
          "id": "user id",
          "username: "uis username"
      },
      "status": "in_process",
      "creation_date": 1476887949,
      "is_joint_purchase": false,
      "total_price": 900,
      "items": [
        {
          "id": 1,
          "title": "Polo shirt",
          "amount": 1,
          "category": {
            "id": 1,
            "title": "Clothes"
          },
          "price": 900,
          "properties": {
            "Size": "S",
            "Colour": "Black"
          }
        }
      ]
    }
  ]
}
```

### GetListOfOrders 

|Method | Address|
|---|---|
|GET|/api/v1/points/accounts/:user_token/orders|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|user_token|String|true|Authorization token of the account|

Response:
```
{
  "status": "ok",
  "result": [
    {
      "id": 2,
      "author": {
          "id": "user id",
          "username: "uis username"
      },
      "status": "in_process",
      "creation_date": 1476887949,
      "is_joint_purchase": false,
      "total_price": 900,
      "items": [
        {
          "id": 1,
          "title": "Polo shirt",
          "amount": 1,
          "category": {
            "id": 1,
            "title": "Clothes"
          },
          "price": 900,
          "properties": {
            "Size": "S",
            "Colour": "Black"
          }
        }
      ]
    }
  ]
}
```
