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

