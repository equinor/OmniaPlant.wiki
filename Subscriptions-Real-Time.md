### General
The subscriptions realtime API is an extension of the general subscriptions API. It allows customers to create temporary real-time streams of IMS timeseries data to an event hub of their choosing. 

Before streaming can commence the customer must first use the realtime/destination endpoint to register their Event Hub connection string. This connection string must contain a write policy which will permit the real-time routing function to write the data points to this hub.

Then customers can create subscriptions to IMS timeseries, with a given lifetime. The default lifetime for a stream is set to 10 m. The maximum allowed lifetime is 35 d. For the duration of the stream, data will be delivered in real-time to the customer hub. Real-time in this context is: as soon as the data is written to the IMS, it will be routed to the customer hub. Delays between the sensors and the IMS can occur. 

### Authorization
Customers will need a Subscriptions.Write permissions to create real-time subscriptions. A service principal with the required permissions will be delivered by the Plant Team  during on-boarding.

###  Data Formats
#### Create Subscription request body
When creating a subscription, the user will have to specify both the tag name of the measurement as well as the systemId of the source system.

```
{
    "name": "ATL.20FT1025_Y",
    "systemId": "JSV"
}
```
The systemId is not the same as the "plant stid code", nor will it always be the prefix of the tag. The following table provides a mapping from plant stid code to systemId for the currently supported systems.

|Name |Plant Sap Code |Plant Stid Code |SystemId |
| ------------- | ------------- | ------------- | ------------- |
| Heidrun  | 1170 | HD | ONO-IMS |
| Kristin | 1175 | KRI | ONO-IMS |
| Norne | 1180 | NOR | ONO-IMS |
| Åsgard A | 1190 | ASGA | ONO-IMS |
| Åsgard B | 1191 | ASGB | ONO-IMS |
| Sleipner A | 1140 | SLA | SLP |
| Sleipner T | 1141 | SLT | SLP |
| Sleipner B | 1142 | SLB | SLP |
| Gudrun | 1163 | GDR | SLP |
| Gina Krogh | 1218 | GKR | SLP |
| Aasta Hansteen | 1219 | AHA | PIMAM |
| Mariner A | 1886 | MARA | PIMAM |
| Mariner B | 1887 | MARB | PIMAM |
| Johan Sverdrup | 1900 | JSV | JSV |
| Johan Sverdrup | 1902 | JSV | JSV |
| Johan Sverdrup | 1903 | JSV | JSV |
| Johan Sverdrup | 1904 | JSV | JSV |
| Grane | 1755 | GRA | GRA |

The system code as well as various other metadata for any given tag can also be found by looking up said tag in the IMS Metadata API

#### Event hub output data
The data will be delivered to the customers event hub on the following format.

```
{
    "schema": "equinor/plant/schemas/ingest/datapoints_v1",
    "data": {
        "items": [
            {
                "name": "ATL.20FT1025_Y",
                "dataPoints": [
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
                "name": "ATL.20FT1026_X",
                "dataPoints": [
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
    }
}
```