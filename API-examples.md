### Get timeseries by id:
```
GET https://<url>/timeseries/<version>/timeseries/b31aa105-6cf2-427f-bf1e-9dcd2ce37490
Host: api.equinor.com
Authorization: <access token>
```
Response:
```
{
  "data": {
    "items": [
      {
        "assetId": "Gudrun",
        "changedTime": "2019-01-17T08:25:59.995Z",
        "createdTime": "2019-01-17T08:25:59.995Z",
        "description": "Pressure Transmitter",
        "externalId": "",
        "id": "b31aa105-6cf2-427f-bf1e-9dcd2ce37490",
        "name": "23PT1234",
        "step": true,
        "unit": "bar"
      }
    ]
  }
}

```
### Get all timeseries metadata objects with a limit on two objects per response:
```
GET https://<url>/timeseries/<version>/timeseries?limit=2 HTTP/1.1
Host: api.equinor.com
Authorization: <access token>
```
Response:
```
{
  "data": {
    "items": [{
      "id": "9a690622-ba45-7445-986a-d538c05f5572",
      "name": "GRA.23PT0001A",
      "description": "Pressure transmitter",
      "step": true,
      "unit": "bar",
      "assetId": "Grane",
      "externalId": "123124",
      "changedTime": "2019-01-21T14:10:46.848Z",
      "createdTime": "2019-01-09T14:50:15.358Z"
    }, {
      "id": "92d5gef7-5e44-4963-87d0-97764bf0220e",
      "name": "GRA.23PT0001B",
      "description": "Pressure transmitter",
      "step": true,
      "unit": "bar",
      "assetId": "Grane",
      "externalId": "789415",
      "changedTime": "2019-01-14T11:17:39.616Z",
      "createdTime": "2019-01-10T08:49:26.315Z"
    }]
  },
  "continuationToken": "eyJ0b2tlbiI6IitSSUQ6TlVCc0FJWVNnVkVtQUFBQUFBQUFBQT09I1JUOjEjVFJDOjIjRlBDOk
FnRUFBUUFXQUNJQXdIOEJBQkVGQU1EUlVmei9Fa0RILysvL2tHZ0JCQUNSU2Y4RyIsInJhbmdlIjp7Im1pbiI6IiIsIm1heCI6IkZGIn19"
}
```
### Get next result set by including a continuation token:
```
GET https://<url>/timeseries/<version>/timeseries?limit=2&continuationToken=eyJ0b2tlbiI6IitSSUQ6TlVCc0FJWVNnVkVvQUFBQUFBQUFBQT09I1JUOjIjVFJDOjQjRlBDOkFnRUFBUUFXQUNJQUFIOEJBQkVGQU1EUlVmei9Fa0RILysvL2tHZ0JCQUNSU2Y4RyIsInJhbmdlIjp7Im1pbiI6IiIsIm1heCI6IkZGIn19 HTTP/1.1
Host: api.equinor.com
Authorization: <access token>
```

### Get timeseries by name:
```
GET https://<url>/timeseries/<version>/timeseries?name=23PT1234 HTTP/1.1
Host: api.equinor.com
Authorization: <access token>
```
### Get timeseries by externalId:
```
GET https://<url>/timeseries/<version>/timeseries/?externalId=systemdId1337
Host: api.equinor.com
Authorization: <access token>
```
### Create one timeseries metadata object:
```
POST https://<url>/timeseries/<version>/timeseries
Host: api.equinor.com
Authorization: <access token>
Request Body: 
{
  "name": "23FT1234",
  "description": "Flow Rate",
  "step": true,
  "unit": "m3/s",
  "assetId": "Åsgard A",
  "externalId": ""
}
```
### Partial update of a timeseries metadata object:
```
PATCH https://<url>/timeseries/<version>/timeseries/b31aa105-6cf2-427f-bf1e-9dcd2ce37490
Host: api.equinor.com
Authorization: <access token>
Request Body: 
{
  "name": "23FT1234_MA",
  "description": "Flow Rate on Åsgard A"
}
```