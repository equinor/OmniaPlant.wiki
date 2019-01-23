### Get timeseries by id:
```
GET https://<url>/timeseries/<version>/timeseries/b31aa105-6cf2-427f-bf1e-9dcd2ce37490
Host: api.equinor.com
Authorization: <access token>
```
And you will get the response:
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