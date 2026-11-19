# How to request

## Setup postman

 [Using Postman](https://github.com/equinor/OmniaPlant/wiki/Postman)

## Metadata

### Get timeseries by id

```http
GET /plant/timeseries/{version}/b31aa105-6cf2-427f-bf1e-9dcd2ce37490 HTTP/1.1
Host: {host}
Connection: keep-alive
Authorization: Bearer {accessToken}
```

Response:

```json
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

### Get all timeseries metadata objects with a limit on two objects per response

```http
GET /plant/timeseries/{version}/?limit=2 HTTP/1.1
Host: {host}
Connection: keep-alive
Authorization: Bearer {accessToken}
```

Response:

```json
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
  "continuationToken": "{continuationToken}"
}
```

Note: ```{continuationToken}``` here will be a string you can use to get the next set of results

### Get next result set by including a continuation token

```http
GET /plant/timeseries/{version}/?limit=2&continuationToken={continuationToken} HTTP/1.1
Host: {host}
Connection: keep-alive
Authorization: Bearer {accessToken}
```

### Get timeseries by name

```http
GET /plant/timeseries/{version}/?name=23PT1234 HTTP/1.1
Host: {host}
Connection: keep-alive
Authorization: Bearer {accessToken}
```

### Get timeseries by name and custom metadata property

```http
GET /plant/timeseries/{version}/?name=19E-FQI__014B&metadata.map=MA%20ProcVal HTTP/1.1
Host: {host}
Connection: keep-alive
Authorization: Bearer {accessToken}
```

### Get timeseries by externalId

```http
GET /plant/timeseries/{version}/?externalId=systemdId1337 HTTP/1.1
Host: {host}
Connection: keep-alive
Authorization: Bearer {accessToken}
```

### Search for timeseries (wildcard)

The below example will search for all timeseries where either name, description or unit contains the word _pressure_ (case insensitive) and among all those timeseries return timeseries objects where the units contains _bar_ (case insensitive)

```http
GET /plant/timeseries/{version}/search?*pressure*?unit=*bar* HTTP/1.1
Host: {host}
Connection: keep-alive
Authorization: Bearer {accessToken}
```

### Create one timeseries metadata object

This endpoint create new timeseries metadata object. If such metadata object already exists, the endpoint returns the existing item. 

```http
POST /plant/timeseries/{version}/ HTTP/1.1
Host: {host}
Connection: keep-alive
Authorization: Bearer {accessToken}
Content-Type: application/json; charset=utf-8
```

```json
{
  "name": "23FT1234",
  "description": "Flow Rate",
  "step": true,
  "unit": "m3/s",
  "assetId": "ASGA",
  "facility": "1190",
  "externalId": ""
}
```


### Get all timeseries history

The example below will get the history details of existing timeseries and name changes for a source in a given timeframe based on the parameters fromDateTime and toDateTime. The changedTime property is the timestamp where a change in the given timeframe happened.

```http
GET /plant/timeseries/{version}/history?source={source}&fromDateTime={fromDateTime}&toDateTime={toDateTime}
Host: {host}
Connection: keep-alive
Authorization: Bearer {accessToken}
Content-Type: application/json; charset=utf-8
```

```json
{
  "data": {
    "items": [
      {
        "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        "changedBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        "changedTime": "2025-05-14T13:56:23.406Z",
        "changes": {
          "additionalProp1": {
            "from": "string",
            "to": "string"
          },
          "additionalProp2": {
            "from": "string",
            "to": "string"
          },
          "additionalProp3": {
            "from": "string",
            "to": "string"
          }
        }
      }
    ]
  }
}
```

### Get or Add timeseries metadata objects

The example below will get the first item as the metadata already exists and will create the second item as it doesn't exists in the database. If the same request is posted at a later time both metadata will exists and they will be returned.

```http
POST /plant/timeseries/{version}/getoradd HTTP/1.1
Host: {host}
Connection: keep-alive
Authorization: Bearer {accessToken}
Content-Type: application/json; charset=utf-8
```

```json
[
  {
  "name": "MY_EXISTING_TAG",
  "description": "Flow Rate",
  "step": false,
  "unit": "m3/s",
  "facility": "1190",
  "externalId": "1234"
  },
  {
  "name": "MY_NEW_TAG",
  "description": "Flow Rate",
  "step": false,
  "unit": "m3/s",
  "facility": "1190",
  "externalId": "5678"
  }
]
```

### Partial update of a timeseries metadata object

```http
PATCH /plant/timeseries/{version}/b31aa105-6cf2-427f-bf1e-9dcd2ce37490 HTTP/1.1
Host: {host}
Connection: keep-alive
Authorization: Bearer {accessToken}
Content-Type: application/json; charset=utf-8
```

```json
{
  "name": "23FT1234_MA",
  "description": "Flow Rate on Åsgard A"
}
```

## Datapoints

### Get data points (timeseries data) within a given time window

```http
GET /plant/timeseries/{version}/{id}/data?startTime=2019-02-05T15:00:00Z&endTime=2019-02-05T15:04:05Z HTTP/1.1
Host: {host}
Connection: keep-alive
Authorization: Bearer {accessToken}
```

Response:

```json
{
  "data": {
    "items": [
      {
        "datapoints": [
          {
            "status": "192",
            "time": "2019-02-05T15:03:56.876Z",
            "value": "0.79"
          },
          {
            "status": "192",
            "time": "2019-02-05T15:04:00.652Z",
            "value": "0.79"
          },
          {
            "status": "192",
            "time": "2019-02-05T15:04:02.029Z",
            "value": "0.79"
          }
        ]
      }
    ]
  }
}
```

### Get data points from multiple timeseries in one request

```http
POST plant/timeseries/{version}/query/data
Host: {host}
Connection: keep-alive
Authorization: Bearer {accessToken}
Content-Type: application/json; charset=utf-8
```

Body:

```json
[{
    "id": "9a690622-ba45-7445-986a-d538c05f5572",
    "startTime": "2019-10-24T00:00:00.000Z",
    "endTime": "2019-10-25T00:00:00.000Z",
    "statusFilter": 192,
    "limit": 1000,
    "includeOutsidePoints": false
},
{
    "id": "3a445646-ac45-7445-124p-d984c05f5566",
    "startTime": "2019-10-24T00:00:00.000Z",
    "endTime": "2019-10-25T00:00:00.000Z",
    "statusFilter": 192,
    "limit": 1000,
    "includeOutsidePoints": false
}]
```

Response:

```json
{
    "data": {
        "items": [
            {
                "id": "9a690622-ba45-7445-986a-d538c05f5572",
                "name": "Pressure",
                "unit": "barg",
                "datapoints": [
                    {
                        "time": "2019-10-24T00:00:00.000Z",
                        "value": 0.180469673390536,
                        "status": 192
                    }
                ]
            },
            {
                "id": "3a445646-ac45-7445-124p-d984c05f5566",
                "name": "Temperature",
                "unit": "C",
                "datapoints": [
                    {
                        "time": "2019-10-24T00:00:00.000Z",
                        "value": -0.25828,
                        "status": 192
                    }
                ]
            }
        ]
    }
}
```

### Retrieve the first data point of a timeseries

```http
GET /plant/timeseries/{version}/{id}/data/first HTTP/1.1
Host: {host}
Connection: keep-alive
Authorization: Bearer {accessToken}
```

### Retrieve the first data point of a timeseries after a given timestamp

```http
GET /plant/timeseries/{version}/{id}/data/first?afterTime=2019-02-18T04:00:00Z HTTP/1.1
Host: {host}
Connection: keep-alive
Authorization: Bearer {accessToken}
```

### Retrieve the latest data point of a timeseries

```http
GET /plant/timeseries/{version}/{id}/data/latest HTTP/1.1
Host: {host}
Connection: keep-alive
Authorization: Bearer {accessToken}
```

### Retrieve the latest data point of a timeseries before a given timestamp

```http
GET /plant/timeseries/{version}/{id}/data/latest?beforeTime=2019-02-18T04:00:00Z HTTP/1.1
Host: {host}
Connection: keep-alive
Authorization: Bearer {accessToken}
```

### Add one or more data points to a timeseries

```http
POST /plant/timeseries/{version}/{id}/data HTTP/1.1
Host: {host}
Connection: keep-alive
Authorization: Bearer {accessToken}
Content-Type: application/json; charset=utf-8
```

```json
{
  "datapoints": [
    {
        "time": "2019-04-12T08:13:44.154Z",
        "value": 0.5,
        "status": 192
    },
    {
        "time": "2019-04-12T08:15:45.232Z",
        "value": 0.51,
        "status": 192
    }
  ]
}
```

### Add one or more data points to multiple timeseries at the same time

```http
POST /plant/timeseries/{version}/data HTTP/1.1
Host: {host}
Connection: keep-alive
Authorization: Bearer {accessToken}
Content-Type: application/json; charset=utf-8
```

```json
{
  "items": [
    {
      "id": "d1b21a84-172e-4a79-8388-4dc91907e84f",
      "datapoints": [
        {
          "time": "2019-04-11T11:17:11.023Z",
          "value": 0.88,
          "status": 192
        },
        {
          "time": "2019-04-11T11:18:21.310Z",
          "value": 0.89,
          "status": 192
        }
      ]
    },
    {
      "id": "92c5eef7-5e00-4970-87d0-96664bf0220e",
      "datapoints": [
        {
          "time": "2019-04-11T11:15:01.011Z",
          "value": 1,
          "status": 192
        },
        {
          "time": "2019-04-11T11:16:32.855Z",
          "value": 2,
          "status": 192
        }
      ]
    }
  ]
}
```

### Delete a timeseries metadata object

```http
DELETE /plant/timeseries/{version}/{id} HTTP/1.1
Host: {host}
Connection: keep-alive
Authorization: Bearer {accessToken}
```

### Delete timeseries data points

```http
DELETE /plant/timeseries/{version}/{id}/data?startTime=2019-02-05T15:00:00Z&endTime=2019-02-05T15:04:05Z HTTP/1.1
Host: {host}
Connection: keep-alive
Authorization: Bearer {accessToken}
```

### Query single timeseries aggregates
Example for timeseries id `8def8fb8-8903-4bf1-a1d7-78d65489da92`
```http
GET /plant/timeseries/{version}/:timeseriesId/data/aggregates?federationSource=TSDB&startTime=2026-04-09T00:00:00Z&endTime=2026-04-13T00:00:00Z&processingInterval=1d&statusFilter=192&includeOutsidePoints=false&Limit=99999&aggregateFunction=avg&aggregateFunction=count
Host: {host}
Connection: keep-alive
Authorization: Bearer {accessToken}
Content-Type: application/json; charset=utf-8
```

### Query multiple timeseries in one request

```http
POST /plant/timeseries/{version}/query/data
Host: {host}
Connection: keep-alive
Authorization: Bearer {accessToken}
Content-Type: application/json; charset=utf-8
```

```json
[
  {
    "id": "c1626d4b-7e62-48f8-98eb-fc0fca16e66c",
    "startTime": "2019-11-01T00:00:00.000Z",
    "endTime": "2019-12-01T00:00:00.000Z",
    "limit": 1000,
    "statusFilter": 192,
    "aggregateFunctions": [
        "avg",
        "min",
        "max",
        "sum",
        "count",
        "stddev",
        "first",
        "last"
    ],
    "processingInterval": "1h",
    "fill": "none",
    "includeOutsidePoints": false
  },
  {
    "id": "d1b21a84-172e-4a79-8388-4dc91907e84f",
    "startTime": "2019-11-01T00:00:00.000Z",
    "endTime": "2019-12-01T00:00:00.000Z",
    "limit": 1000,
    "statusFilter": [0, 64, 192],
    "aggregateFunctions": [
        "avg",
        "min",
        "max",
        "sum",
        "count",
        "stddev",
        "first",
        "last"
    ],
    "processingInterval": "1h",
    "fill": "none",
    "includeOutsidePoints": false
  }
]
```

## Federation

### All endpoints in [datapoints](https://github.com/equinor/OmniaPlant/wiki/API-examples#datapoints) supported with [limitations](https://github.com/equinor/OmniaPlant/wiki/Timeseries-Data#federation-introduced-in-version-17).

Use parameter federationSource=IMS for on premise" historians or federationSource=DataLake for DataLake

### Get data points (timeseries data) within a given time window by facility, name and/or terminal.

```http
GET /plant/timeseries/{version}/query/data?facility={facility}&name={name}&{terminal_if_supported}&startTime=2021-10-05T15:00:00Z&endTime=2021-10-05T15:04:05Z HTTP/1.1
Host: {host}
Connection: keep-alive
Authorization: Bearer {accessToken}
```

Response:

```json
{
  "data": {
    "items": [
      {
        "facility": "{facility}",
        "name": "{name}",
        "terminal": "{terminal}",
        "datapoints": [
          {
            "status": "192",
            "time": "2019-02-05T15:03:56.876Z",
            "value": "0.79"
          },
          {
            "status": "192",
            "time": "2019-02-05T15:04:00.652Z",
            "value": "0.79"
          },
          {
            "status": "192",
            "time": "2019-02-05T15:04:02.029Z",
            "value": "0.79"
          }
        ]
      }
    ]
  },
  "federated": true
}
```

## Streaming Subscriptions

### Retrieve all streaming subscriptions registered to your customer instance
```http
GET /plant/timeseries/{version}/streaming/subscriptions HTTP/1.1
Host: {host}
Connection: keep-alive
Authorization: Bearer {accessToken}
```

Response:

```json
[
    {
        "id": "27d99202-c273-4d49-b3b5-9d03176d0078"
    },
    {
        "id": "672088f6-412d-41f6-b1fb-b2050baaed76"
    },
    {
        "id": "764fbd7d-18a1-4780-a81a-25da73e6b3ca"
    },
    {
        "id": "dfdefc98-1ae4-428b-a6d7-55656cc54033"
    }
]
```

### Create streaming subscription to two timeseries tags for your customer instance
```http
POST /plant/timeseries/{version}/streaming/subscriptions HTTP/1.1
Host: {host}
Connection: keep-alive
Authorization: Bearer {accessToken}
```

```json
[
    {
        "id": "4ec07552-7334-47f8-ac9f-666e65304b1a"
    },
    {
        "id": "ebe027bd-38d1-40ee-adeb-3e275b073d5d"
    }
]
```

### Delete timeseries subscription for your customer instance
```http
DELETE /plant/timeseries/{version}/streaming/subscriptions/{id} HTTP/1.1
Host: {host}
Connection: keep-alive
Authorization: Bearer {accessToken}
```

### Set Event Hub streaming destination for your customer instance
```http
POST /plant/timeseries/{version}/streaming/destination HTTP/1.1
Host: {host}
Connection: keep-alive
Authorization: Bearer {accessToken}
```

```json
{
    "connectionString": "Endpoint=sb://{EventHubNameSpace}.servicebus.windows.net/;SharedAccessKeyName={SharedAccessKeyName};SharedAccessKey={SharedAccessKey};EntityPath={EventHubName}"
}
```