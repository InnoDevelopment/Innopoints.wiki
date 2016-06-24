### GetAccountInfo
Get information about innopoints account. For now it returns _owner_ and _points amount_.

|Method | Address|
|---|---|
|GET|/points/api/v1/accounts/<user_token>|

|Parameter|Type|Required|Description|
|---|---|---|---|
|user_token|String|true|Authorization token of the account|
Response:
``` 
{
  result: {
    owner: id // id of user account in uis system
    points_amount: 100
  },
  status: 'ok'
}
```



