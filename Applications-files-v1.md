## Work with files methods
### UploadFiles
Upload files on the server. Maximum size of the file is _10Mb_.

|Method | Address|
|---|---|
|POST|/api/v1/points/accounts/:token/files|

|Url parameter|Type|Required|Description|
|---|---|---|---|
|token|String|true|user token in accounts microservice|

Response:
```
{
  result: [
     1, // id of the file
     2
  ],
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
|file_id|Integer|true|Id of a file|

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
|file_id|Integer|true|Id of a file|

Response:
```
{
  status: 'ok'
}
```