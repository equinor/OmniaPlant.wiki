### General
Real time streaming provides a way for consuming applications to subscribe to real time streams of IMS timeseries data for specified tags.

Before streaming can commence the customer must first use the SetRealTimeDestination (`/streaming/destination`) endpoint to register their Event Hub connection string. This connection string must contain a write policy which will permit the real-time routing function to write the data points to this hub. After the destination hub is set, data will be delivered in real-time to the customer hub.

***

### Authorization
Customers will need a Subscriptions.Write permission to create real-time subscriptions. A service principal with the required permissions will be delivered by the Plant Team during on-boarding.

###  Data Formats
~~#### Create Subscription request body
When creating a subscription, the user will have to specify a list of timeseries ids for which a subscription should be created.~~

```
[
    {
        "id": "4ec07552-7334-47f8-ac9f-666e65304b1a"
    },
    {
        "id": "ebe027bd-38d1-40ee-adeb-3e275b073d5d"
    }
]
```

#### Event hub output data
The data will be delivered to the customers event hub on the following format.

```
{
    "data": {
        "items": [
            {
                "id": "f69ec89b-494b-4e07-9da2-7c89489e3346",
                "datapoints": [
                    {
                        "time": "2018-11-30T10:00:00.000Z",
                        "value": 124.5,
                        "status": 192
                    },
                    {
                        "time": "2018-11-30T10:01:00.000Z",
                        "value": 124.6,
                        "status": 192
                    }
                ]
            },
            {
                "id": "f69ec89b-494b-4e07-9da2-7c89489e3346",
                "datapoints": [
                    {
                        "time": "2018-11-30T10:00:00.000Z",
                        "value": 224.5,
                        "status": 192
                    },
                    {
                        "time": "2018-11-30T10:01:00.000Z",
                        "value": 224.6,
                        "status": 192
                    }
                ]
            }
        ]
    },
    "schema":"equinor/plant/schemas/ingest/datapoints_v2"
}
```

### Setup
<Describe>

#### Prerequisites
* Azure Event Hub
* Registered as customer with a customerID

#### Set stream destination
The stream destination is where the timeseries event data will be sent to. 
A single stream destination can be set for each customer.
Azure Event Hub is the only type of destination supported.

##### Steps
The stream destination is set using the endpoint:
```
POST /streaming/destination
```
With request body:
```
{ "connectionString": "<connection-string-to-event-hub>" }
```

#### Create real time subscription
<Intro>

##### Steps
A subscription is made using the endpoint:
```
POST /streaming/subscriptions
```
The timeseries which subscriptions should be created for should be specified with their ids in the request body as follows:
```
[
    {
        "id": "4ec07552-7334-47f8-ac9f-666e65304b1a"
    },
    {
        "id": "ebe027bd-38d1-40ee-adeb-3e275b073d5d"
    }
]
```

### Get stream data from event hub