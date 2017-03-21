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
      id: 123,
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
    id: 23,
    owner: 12, // user id in accounts microservice
    points_amount: 100
  },
  status: 'ok'
}
```

### UpdateAccount
Update innopoints account. For now it is possible to update only _points amount_. Allows to _increase_ or _decrease_ points amount of an account. It is not possible to withdraw more points than an account has. 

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
  points_amount: 200, // new points amount
  action: 'increase' // 'decrease'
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

### GetAllUserApplications

|Method | Address|
|---|---|
|GET|/api/v1/points/admin/:admin_token/accounts/:account_id/applications|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|admin_token|String|true|Authorization token of the admin|
|account_id|Integer|true|Id of an account|
|skip|Integer|false|number of applications to skip|
|limit|Integer|false|total number of applications to return|

Response:

```
{
  "status": "ok",
  "result": [
    {
      "id": 4,
      "type": "personal",
      "author": '57c197fc636b0300057ddad2',
      "comment": "",
      "status": "rework",
      "creation_date": "2016-09-07 19:56:16 +0300",
      "rework_comment": "Some comment", // Only if the status == "rework". Can be null or a string.
      "work": [
        {
          "activity": {
            "id": 1,
            "title": "Activity 1",
            "type": "hourly",
            "price": 100,
            "category": {
              "id": 1,
              "title": "Category 1"
            }
          },
          "actor": '57c197fc636b0300057ddad2',
          "amount": 2,
          "total_price": 200
        }
      ],
      "files": [
        {
          "id": 1,
          "filename": "top.jpg"
        }
      ]
    },
    {
      "id": 5,
      "type": "group",
      "author": '57c197fc636b0300057ddad2',
      "comment": "",
      "status": "approved",
      "creation_date": "2016-09-07 19:56:21 +0300",
      "work": [
        {
          "activity": {
            "id": 1,
            "title": "Activity 1",
            "type": "hourly",
            "price": 100,
            "category": {
              "id": 1,
              "title": "Category 1"
            }
          },
          "actor": '57c197fc636b0300057ddad2',
          "amount": 2,
          "total_price": 200
        },
        {
          "activity": {
            "id": 2,
            "title": "Activity 2",
            "type": "permanent",
            "price": 200,
            "category": {
              "id": 2,
              "title": "Category 2"
            }
          },
          "actor": '57c197fc636b0300057ddad1',
          "amount": null,
          "total_price": 200
        }
      ],
      "files": [
        {
          "id": 1,
          "filename": "top.jpg"
        }
      ]
    }
  ]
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
      "id": 3,
      "type": "personal",
      "author": "1",
      "comment": "",
      "status": "rejected",
      "creation_date": "2016-09-07 19:56:04 +0300",
      "rework_comment": "Some comment", // If status == "rework". Can be null or a string.
      "work": [
        {
          "activity": {
            "id": 1,
            "title": "Activity 1",
            "type": "hourly",
            "price": 100,
            "category": {
              "id": 1,
              "title": "Category 1"
            }
          },
          "actor": "1",
          "amount": null,
          "total_price": 0
        }
      ],
      "files": [
        {
          "id": 1,
          "filename": "top.jpg"
        }
      ]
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
    type: 'personal', //'group'
    work: [

        {
              actor: 1, // id of user in accounts microservice. Has to be the same as id of user with :token if type personal
              activity_id: 1 // id of activity
              amount: 3, # null for permanent activities
          },
          {
            ...
          }

    ],
    comment: "",
    files: [ // Array of ids 
        1,
        2
    ]
  }
}
```
Reponse:
```
{
    "status": "ok",
    "result": {
        "id": "1"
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
      "id": 3,
      "type": "personal",
      "author": "1",
      "comment": "",
      "status": "rejected",
      "creation_date": "2016-09-07 19:56:04 +0300",
      "work": [
        {
          "activity": {
            "id": 1,
            "title": "Activity 1",
            "type": "hourly",
            "price": 100,
            "category": {
              "id": 1,
              "title": "Category 1"
            }
          },
          "actor": "1",
          "amount": null,
          "total_price": 0
        }
      ],
      "files": [
        {
          "id": 1,
          "filename": "top.jpg"
        }
      ]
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
    type: 'personal', //'group'
    work: [

        {
              actor: 1, // id of user in accounts microservice. Has to be the same as id of user with :token if type personal
              activity_id: 1 // id of activity
              amount: 3, # null for permanent activities
          },
          {
            ...
          }

    ],
    comment: "",
    files: [ // Array of ids
        1
    ]
  }
}
```

Response:
```
{
  result: {
    id: 123 // Application id
  },
  status: 'ok'
}
```

### ChangeApplicationStatus
It is possible to change status of _in_process_ application. 

|Method | Address|
|---|---|
|PUT|/api/v1/points/admin/:admin_token/accounts/:account_id/applications/:application_id/:action|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|admin_token|String|true|administrator token in accounts microservice|
|application_id|String|true|id of an application|
|action|String|true|Can be _reject_, _approve_, _to_rework_ |

In case of _to_rework_ action it is possible to send ```comment``` parameter in the body.

Response:
```
{
    "status": "ok",
    "result": {
        "id": "1"
    }
}
```