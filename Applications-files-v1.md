## Work with files methods
### UploadFile
Uploads file on the server. Maximum size of the file is _10Mb_.

|Method | Address|
|---|---|
|POST|/api/v1/points/accounts/:token/files|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|token|String|true|user token in accounts microservice|

Response:
```
{
  result: {
    id: 1 // id of the file
  },
  status: 'ok'
}
```

### DownloadFile
Downloads uploaded file.

|Method | Address|
|---|---|
|GET|/api/v1/points/accounts/:token/files/:file_id|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|token|String|true|user token in accounts microservice|
|file_id|Integer|true|Id of an file|

Response:
```
{
  status: 'ok'
}
```

### DeleteFile
Delete uploaded file.

|Method | Address|
|---|---|
|GET|/api/v1/points/accounts/:token/files/:file_id|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|token|String|true|user token in accounts microservice|
|file_id|Integer|true|Id of an file|

Response:
```
{
  status: 'ok'
}
```