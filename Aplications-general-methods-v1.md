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

