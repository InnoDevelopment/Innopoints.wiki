## Regular user methods
### GetAccountInfo
Get information about innopoints account. For now it returns _owner_ and _points amount_.

|Method | Address|
|---|---|
|GET|/api/v1/points/accounts/:user_token|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|user_token|String|true|Authorization token of the account|
Response:
``` 
{
  result: {
    id: 1,
    owner: '57c197fc636b0300057ddad2', // id of user account in accounts microservice
    type: '', // student/admin
    points_amount: 100 // only for students
  },
  status: 'ok'
}
```

### CreateAccount
Create new account in Innopoints system

|Method | Address|
|---|---|
|POST|/api/v1/points/accounts/:user_token|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|user_token|String|true|Authorization token of the account|
Response:
``` 
{
  result: {
    owner: '57c197fc636b0300057ddad2', // id of user account in accounts microservice
    points_amount: 0
  },
  status: 'ok'
}
```

### CreateApplication

|Method | Address|
|---|---|
|POST|/api/v1/points/accounts/:user_token/applications|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|user_token|String|true|Authorization token of the account|

Body request parameters:
```
{
  application: {
    type: 'personal', //'group'
    work: [
      
        {
              actor: '57c197fc636b0300057ddad2', // id of user in accounts microservice. Has to be the same as id of user with :token if type personal
              activity_id: 1 // id of activity
              amount: 3, # null for permanent activities
          },
          {
            ...
          }
      
    ],
    comment: ""
  }
}
```
Response:
```
{
  result: {
    id: 123 // id of application
  },
  status: 'ok'
}
```

### GetAllUserApplications

|Method | Address|
|---|---|
|GET|/api/v1/points/accounts/:user_token/applications|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|user_token|String|true|Authorization token of the account|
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
          "filename": "top.jpg",
          "type": "jpg"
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
      "files": []
    }
  ]
}
```

### GetUserApplicationsWithParticularStatus

|Method | Address|
|---|---|
|GET|/api/v1/points/accounts/:user_token/applications/:status|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|user_token|String|true|Authorization token of the account|
|skip|Integer|false|number of applications to skip|
|limit|Integer|false|total number of applications to return|
|status|String|true|Can be 'in_process', 'rejected', 'rework', 'approved'|

Response is the same as for GetAllUsersApplications
### GetParticularUserApplication

|Method | Address|
|---|---|
|GET|/api/v1/points/accounts/:user_token/applications/:application_id|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|user_token|String|true|Authorization token of the account|
|application_id|String|true|Id of application|

Response:
```
{
  "status": "ok",
  "result": {
    "id": 3,
    "type": "personal",
    "author": '57c197fc636b0300057ddad2',
    "comment": "",
    "status": "rejected",
    "creation_date": "2016-09-07 19:56:04 +0300",
    "rework_comment": "Some comment", // If the status == "rework". Can be null or a string.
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
        "amount": null,
        "total_price": 0
      }
    ],
    "files": []
  }
```
### GetFile
Link to download a file

|Method | Address|
|---|---|
|GET|/api/v1/points/accounts/:user_token/files/:file_id|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|user_token|String|true|Authorization token of the account|
|file_id|Integer|true|Id of file|

### DeleteFile
Link to delete a file

|Method | Address|
|---|---|
|DELETE|/api/v1/points/accounts/:user_token/files/:file_id|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|user_token|String|true|Authorization token of the account|
|file_id|Integer|true|Id of file|

### UpdateApplication
It is not possible to change type of application and therefore parameters corresponding to another type of application

|Method | Address|
|---|---|
|PUT|/api/v1/points/accounts/:user_token/applications/:application_id|


|Url parameter|Type|Required|Description|
|---|---|---|---|
|user_token|String|true|Authorization token of the account|
|application_id|String|true|Id of application|

Body parameters:
```
{
  application: {
    type: 'personal', //'group'
    work: [
          {
              actor: '57c197fc636b0300057ddad2', // id of user in accounts microservice. Has to be the same as id of user with :token if type personal
              activity_id: 1 // id of activity
              amount: 3, # null for permanent activities
          },
          {
            ...
          }
    ],
    comment: ""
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

### SendForApproval
Only for applications with status _rework_

|Method | Address|
|---|---|
|PUT|/api/v1/points/accounts/:user_token/applications/:application_id/approve|


|Url parameter|Type|Required|Description|
|---|---|---|---|
|user_token|String|true|Authorization token of the account|
|application_id|String|true|Id of application|

Response:
```
{
  status: 'ok',
  result: {
    description: 'APPLICATION IS SENT TO APPROVAL'
  }
}
```

### DeleteApplication
Only for applications with status _in_process_ or _rework_


|Method | Address|
|---|---|
|DELETE|/api/v1/points/accounts/:user_token/applications/:application_id|


|Url parameter|Type|Required|Description|
|---|---|---|---|
|user_token|String|true|Authorization token of the account|
|application_id|String|true|Id of application|

Response:
```
{
  status: 'ok',
  result: {
    description: 'Application was deleted'
  }
}
```