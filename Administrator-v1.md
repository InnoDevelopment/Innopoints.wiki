## Administrator methods
### GetAccounts
Get list of accounts

|Method | Address|
|---|---|
|GET|/api/v1/points/admin/:admin_token/accounts|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|admin_token|String|true|administrator token in accounts microservice|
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
|GET|/api/v1/points/admin/:admin_token/accounts/:account_id|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|admin_token|String|true|administrator token in accounts microservice|
|account_id|String|true|id of user account in innopoints microservice|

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
|PUT|/api/v1/points/admin/:admin_token/accounts/:account_id|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|admin_token|String|true|administrator token in accounts microservice|
|account_id|String|true|id of user account in innopoints microservice|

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
|GET|/api/v1/points/admin/:admin_token/applications/:status|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|admin_token|String|true|administrator token in accounts microservice|
|status|String|true|Can be _in_process_, _rework_, _approved_, _rejected_ |

Response:
```
{
    "status": "ok",
    "result": [
        {
            "_id": "577f604d0000000000000000",
            "author": {
                "id": "5777b5cb9c054113671c1d1d",
                "uis_id": 1
            },
            "type": "personal",
            "status": "approved",
            "creation_date": "2016-07-08 08:11:57 UTC"
        },
        {

        }
    ]
}
```

### CreateApplication
For administrator it is possible to create only _group_ type of application!

|Method | Address|
|---|---|
|POST|/api/v1/points/admin/:admin_token/applications|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|admin_token|String|true|administrator token in accounts microservice|

Body parameters:
```
{
  application: {
    type: 'group', // Can be only group for administrators.
    // If type = 'group' then 'personal' field equals null
    personal: null,
    group: {
      work: [
        {
        actor: 1, // id of user in accounts microservice  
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
        },
        {
          ...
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
    comment: ''
  }
}
```
Reponse:
```
{
    "status": "ok",
    "result": {
        "_id": "577f6b7c0000000000000000"
    }
}
```

### GetApplication

|Method | Address|
|---|---|
|GET|/api/v1/points/admin/:admin_token/accounts/:account_id/applications/:application_id|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|admin_token|String|true|administrator token in accounts microservice|
|application_id|String|true|id of an application|

Response:
```
{
    "status": "ok",
    "result": {
        "type": "personal",
        "personal": {
            "work": {
                "activity": {
                    "_id": "576e87479c0541471c395a97",
                    "title": "Первое место",
                    "type": "permanent",
                    "category": {
                        "_id": "576e87479c0541471c395a00",
                        "title": "Sport"
                    },
                    "price": 100
                },
                "amount": null
            }
        },
        "group": null,
        "files": [],
        "comment": "Some comment",
        "author": 1,
        "creation_date": "2016-07-08 08:11:57 UTC",
        "status": "rejected",
        "_id": "577f604d0000000000000000"
    }
}
```

### UpdateApplication
It is not possible to update type of the application.

|Method | Address|
|---|---|
|PUT|/api/v1/points/admin/:admin_token/accounts/:account_id/applications/:application_id|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|admin_token|String|true|administrator token in accounts microservice|
|application_id|String|true|id of an application|

Body parameters:
```
{
  application: {
        personal: {
            work: {
                activity: {
                    _id: '576a9dcc9c05411ca409cc88',
                    title: 'Волонтер мероприятия',
                    type: 'hourly',
                    category: {
                      _id: 'some id',
                      title: 'Волонтерство'
                    },
                    price: 100
                },
                amount: 4, # null for permanent activity
            }
        },
        group: null,
        files: [
            {
                filename: 'newfile.jpg',
                tempfile: '#<Tempfile:/tmp/RackMultipart20160624-29189-m0ztz3.jpg>',
                type: 'image/jpeg',
                head: 'Content-Disposition: form-data; name=\"test_file\"; filename=\"weather-1.jpg\"\r\nContent-Type: image/jpeg\r\n"'
            }
        ],
        comment: 'Some new comment'
    }
  }
}
```

Response:
```
{
  result: {
    _id: 123 // Application id
  },
  status: 'ok'
}
```

### ChangeApplicationStatus
It is possible to change status of _in_process_ application

|Method | Address|
|---|---|
|PUT|/api/v1/points/admin/:admin_token/accounts/:account_id/applications/:application_id/:action|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|admin_token|String|true|administrator token in accounts microservice|
|application_id|String|true|id of an application|
|action|String|true|Can be _reject_, _approve_, _to_rework_ |

Response:
```
{
    "status": "ok",
    "result": {
        "_id": "577f6bef0000000000000000"
    }
}
```

