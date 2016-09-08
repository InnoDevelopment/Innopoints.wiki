## Regular user methods
### GetItems
Get list of all items.

|Method | Address|
|---|---|
|GET|/api/v1/points/shop/items|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|skip|Integer|false|number of records to skip|
|limit|Integer|false|number of records to limit|
|fields|String|false|Fields to sort. Can be _title_, _price_ or both separated by comma. Default _title_|
|order|String|false|Can be _ASC_ or _DESC_. Default _ASC_|
Response:
```
{
  "status": "ok",
  "result": [
    {
      "id": 5,
      "quantity": 0,
      "category": {
        "id": 2,
        "title": "Food"
      },
      "title": "Pizza",
      "image_link": "/public/items/5.jpg",
      "price": 500,
      "possible_joint_purchase": true,
      "max_buyers": 2, // absent if "possible_joint_purchase" == false
      "options": null
    },
    {
      "combinations": { // Absent if 'options' == null
        "{\"Size\"=>\"S\", \"Colour\"=>\"Black\"}": {
          "id": 1,
          "quantity": 2
        },
        "{\"Size\"=>\"M\", \"Colour\"=>\"Black\"}": {
          "id": 2,
          "quantity": 2
        },
        "{\"Size\"=>\"S\", \"Colour\"=>\"Yellow\"}": {
          "id": 3,
          "quantity": 2
        },
        "{\"Size\"=>\"M\", \"Colour\"=>\"Yellow\"}": {
          "id": 4,
          "quantity": 2
        }
      },
      "category": {
        "id": 1,
        "title": "Clothes"
      },
      "title": "Polo shirt",
      "image_link": "/public/items/1.jpg",
      "id": 1,
      "price": 900,
      "possible_joint_purchase": false,
      "options": [
        {
          "title": "Size",
          "values": [
            "M",
            "S"
          ]
        },
        {
          "title": "Colour",
          "values": [
            "Black",
            "Yellow"
          ]
        }
      ]
    }
  ]
}
```

### GetItemsInCategory
Get list of items in one category.

|Method | Address|
|---|---|
|GET|/api/v1/points/shop/items/category/:category_id|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|skip|Integer|false|number of records to skip|
|limit|Integer|false|number of records to limit|
|fields|String|false|Fields to sort. Can be _title_, _price_ or both separated by comma. Default _title_|
|order|String|false|Can be _ASC_ or _DESC_. Default _ASC_|
|category_id|Integer|true|Id of a category|

Response is the same as for GetItems

### GetItem
Get info about an item.

|Method | Address|
|---|---|
|GET|/api/v1/points/shop/items/:item_id|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|item_id|Integer|true|Id of an item|

Response:
```
{
    "status": "ok",
    "result": {
        "combinations": {
            "{\"Размер\"=>\"S\", \"Цвет\"=>\"Черный\"}": {
                "id": 3,
                "quantity": 1
            },
            "{\"Размер\"=>\"M\", \"Цвет\"=>\"Черный\"}": {
                "id": 4,
                "quantity": 2
            },
            "{\"Размер\"=>\"S\", \"Цвет\"=>\"Желтый\"}": {
                "id": 5,
                "quantity": 1
            },
            "{\"Размер\"=>\"M\", \"Цвет\"=>\"Желтый\"}": {
                "id": 6,
                "quantity": 2
            }
        },
        "id": 3,
        "price": 900,
        "possible_joint_purchase": false,
        "max_buyers": 3, // absent if possible_joint_purchase = false
        "options": [
            {
                "title": "Размер",
                "values": [
                    "M",
                    "S"
                ]
            },
            {
                "title": "Цвет",
                "values": [
                    "Черный",
                    "Желтый"
                ]
            }
        ]
    }
}
```

### GetActivities
Get list of all activities.

|Method | Address|
|---|---|
|GET|/api/v1/points/activities|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|skip|Integer|false|number of records to skip|
|limit|Integer|false|number of records to limit|
Response:
```
{
    "status": "ok",
    "result": [
        {
            "id": 1,
            "title": "Участие в соревновании",
            "type": "permanent",
            "category": {
                "id": 2,
                "title": "Спортивное направление"
            },
            "price": 100
        },
        {

        }
    ]
  }
```
### GetActivitiesInCategory
Get activities which belong to some category

|Method | Address|
|---|---|
|GET|/api/v1/points/activities/:category_id|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|category_id|String|true|Id of category|
|skip|Integer|false|number of records to skip|
|limit|Integer|false|number of records to limit|
Response:
```
  {
    "status": "ok",
    "result": [
        {
            "id": 1,
            "title": "Участие в соревновании",
            "type": "permanent",
            "category": {
                "id": 2,
                "title": "Спортивное направление"
            },
            "price": 100
        },
        {

        }
    ]
  }
```

### GetCategories
Get list of categories

|Method | Address|
|---|---|
|GET|/api/v1/points/categories|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|skip|Integer|false|number of records to skip|
|limit|Integer|false|number of records to limit|

Response:
```
{
  "status": "ok",
  "result": [
        {
            "id": 1,
            "title": "Спортивное направление"
        },
        {

        }
  ]
}
```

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
    owner: id, // id of user account in accounts microservice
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
    owner: id, // id of user account in accounts microservice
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
        {
              actor: 1, // id of user in accounts microservice. Has to be the same as id of user with :token if type personal
              activity_id: 1 // id of activity
              amount: 3, # null for permanent activities
          },
          {
            ...
          }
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
      "author": "1",
      "comment": "",
      "status": "approved",
      "creation_date": "2016-09-07 19:56:16 +0300",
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
      "author": "1",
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
          "actor": "1",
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
          "actor": "3",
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
              actor: 1, // id of user in accounts microservice. Has to be the same as id of user with :token if type personal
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