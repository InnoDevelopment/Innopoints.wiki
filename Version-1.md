### GetAccountInfo
Get information about innopoints account. For now it returns _owner_ and _points amount_.

|Method | Address|
|---|---|
|GET|/points/api/v1/accounts/<user_token>|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|user_token|String|true|Authorization token of the account|
Response:
``` 
{
  result: {
    owner: id // id of user account in accounts microservice
    points_amount: 100
  },
  status: 'ok'
}
```

### CreateAccount
Create new account in Innopoints system

|Method | Address|
|---|---|
|POST|/points/api/v1/accounts/<user_token>|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|user_token|String|true|Authorization token of the account|
Response:
``` 
{
  result: {
    owner: id, // id of user account in accounts microservice
    points_amount: 0
  },
  status: 'ok'
}
```

### CreateApplication

|Method | Address|
|---|---|
|POST|/points/api/v1/accounts/<user_token>/applications|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|user_token|String|true|Authorization token of the account|

Body request parameters:
```
{
  application: {
    type: 'personal', // Can be only group or personal.
    // Fields personal and group depends on type of application.
    // If type = 'personal' then 'group' field equals null
    // If type = 'group' then 'personal' field equals null
    personal: {
      work: {  
        activity: { 
            _id: '576a9dcc9c05411ca409cc88',
            title: 'Волонтер мероприятия',
            type: 'hourly', 
            category: {
                _id: '576a9dcc9c05411ca213112',
                title: 'Волонтерство'
            },
            price: 100
        },
        amount: 3, # null for permanent activities
        total_price: 300
      }
    },
    group: {
      work: [
        {
          // The same as for personal
        },
        {
          ...
        }
      ]
    },
    files: [  // Empty or contains files 
      {
        filename: 'weather-1.jpg',
        tempfile: '#<Tempfile:/tmp/RackMultipart20160624-29189-m0ztz3.jpg>',
        type: 'image/jpeg',
        head: 'Content-Disposition: form-data; name=\"test_file\"; filename=\"weather-1.jpg\"\r\nContent-Type: image/jpeg\r\n"'
      }
    ],
    commentary: ''
  }
}

Response:
```
{
  result: {
    _id: 123 // id of application
  },
  status: 'ok'
}
```

### GetAllUserApplications

