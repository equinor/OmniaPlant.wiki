# Introduction to the Omnia Plant APIs

The Omnia Plant APIs are a set of APIs where developers can access timeseries metadata, data and functionality from Omnia. A timeseries consists of a sequence of data points, such as a heat exchanger having a pressure timeseries that records a data point in units of bar every second.

The Omnia Plant APIs are based on a RESTful architecture style that uses HTTP requests such as GET, PUT, POST and PATCH to manage the data resources, and the payload is encoded in JSON (with Protobuf as an additional option). REST APIs are easily available without need for specialized software or drivers to connect. It is easy for web applications and any other software that can communicate over the internet to gain access and use the API, independent of platform.

The Omnia Plant APIs shall speak the same language as its users, the user shall know what functionality to expect from each endpoint and it shall be simple to get up to speed on how to use the API. The data fields shall capture the very essence of the domain objects, and not the underlying implementation details from the source system.

## Documentation

You can find some [examples](https://github.com/equinor/OmniaPlant/wiki/API-examples) and description on usage here on this wiki, while more details on all the endpoints and description of their parameters can be found in the [APIM API browser](https://api.equinor.com/docs/services/).

## Authentication

The Omnia Plant APIs use OAuth 2.0 for authentication and supports both user authentication (OAuth 2.0 authorization code grant) and service-to-service authentication (OAuth 2.0 client credentials grant).

See [Authentication & Authorization](https://github.com/equinor/OmniaPlant/wiki/Authentication-&-Authorization) for details.

## Date and time format
All date and time information (i.e. timestamps) are based on UTC (Universal Time Coordinated) and formatted according to RFC3339 (<https://www.ietf.org/rfc/rfc3339.txt>). The highest precision supported in Omnia Plant Data Platform is 100 nanoseconds (10^-7 s). The format is then "yyyy'-'MM'-'dd'T'HH':'mm':'ss.fffFFFFZ". The API will return the same precision as you find in the data ingested into the platform.

* If a timeseries only have seconds as the highest precision, the timestamp returned will e.g. be '2019-02-19T15:00:05.000Z'.
* If a timeseries only have milliseconds (10^-3s) as the highest precision, the timestamp returned will e.g. be '2019-02-19T15:00:05.852Z'
* If a timeseries have microseconds (10^-6s) as the highest precision, the timestamp returned will e.g. be '2019-02-19T15:00:05.852841Z'
* If a timeseries have 100 nanoseconds (10^-7s) as the highest precision, the timestamp returned will e.g. be '2019-02-19T15:00:05.8528416Z'

For request examples and details on how to test the API using [Postman](https://www.getpostman.com/), see the [API Examples](https://github.com/equinor/OmniaPlant/wiki/API-examples) wiki page.