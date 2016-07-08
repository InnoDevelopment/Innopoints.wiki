## Administrator methods
### GetAccounts
Get list of accounts

|Method | Address|
|---|---|
|GET|/points/api/v1/admin/:admin_token/accounts|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|admin_token|Integer|true|administrator token in accounts microservice|
|skip|Integer|false|number of records to skip|
|limit|Integer|false|number of records to limit|
Response:
```
{
  result: [
    {
      _id: 123,
      owner: 12, // user id in accounts microservice
      points_amount: 100
    },
    {
      ...
    }
  ],
  status: 'ok'
}
```

### GetAccount
Get info about account

|Method | Address|
|---|---|
|GET|/points/api/v1/admin/:admin_token/accounts/:account_id|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|admin_token|Integer|true|administrator token in accounts microservice|
|account_id|Integer|true|id of user account in innopoints microservice|

Response:
```
{
  result: {
    _id: 23,
    owner: 12, // user id in accounts microservice
    points_amount: 100
  },
  status: 'ok'
}
```

### UpdateAccount
Update innopoints account. For now it is possible to update only _points amount_.

|Method | Address|
|---|---|
|PUT|/points/api/v1/admin/:admin_token/accounts/:account_id|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|admin_token|Integer|false|administrator token in accounts microservice|
|account_id|Integer|false|id of user account in innopoints microservice|

Body parameters:
```
{
  points_amount: 200 // new points amount
}
```

Response:
```
{
  result: {
    description: 'POINTS AMOUNT WAS UPDATED'
  },
  status: 'ok'
}
```

### GetApplicationsWithStatus
Get list of applications with particular status

|Method | Address|
|---|---|
|GET|/points/api/v1/admin/:admin_token/applications/:status|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|admin_token|Integer|true|administrator token in accounts microservice|
|status|String|true|Can be _in_process_, _rework_, _approved_, _rejected_ |

