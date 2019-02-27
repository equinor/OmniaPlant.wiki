# Introduction to Omnia Timeseries API

Omnia Timeseres API OpenAPI documentation is publicly available at: 

https://api-test.portal.equinor.com/docs/services

The Omnia Timeseries API is an application programming interface where developers can access timeseries metadata, data and functionality from Omnia. A timeseries consists of a sequence of data points, such as a heat exchanger having a pressure timeseries that records a data point in units of bar every second.

The Timeseries API is based on a RESTful architecture style that uses HTTP requests such as GET, PUT, POST and PATCH to manage the data resources, and the payload is encoded in JSON. REST APIs are easily available without need for specialized software or drivers to connect. It is easy for web applications and any other software that can communicate over the internet to gain access and use the API, independent of platform.

The Timeseries API shall speak the same language as its users, the user shall know what functionality to expect from each endpoint and it shall be simple to get up to speed on how to use the API. The data fields shall capture the very essence of the domain objects, and not the underlying implementation details from the source system.

The API versioning is following a [major.minor] schema. A major release includes breaking changes from the previous release. Examples of breaking changes are typical:
* A deprecated API functionality
* New required query parameters
* Changes in URIs
* Changes in field names

When a major version is released, the previous one will automatically be set to deprecated which means the previous version will be available for 12 months before its being shut down. 

Minor releases have no breaking changes, but customers are recommended to look into the changes as soon as possible. Examples of minor changes are typical:
* New fields added in the response
* New optional query parameters
* New API functionality
* Non-breaking bug fixes

The Timeseries API uses OAuth 2.0 for authentication and supports both user authentication (OAuth 2.0 authorization code grant) and service-to-service authentication (OAuth 2.0 client credentials grant).

All date and time information (i.e. timestamps) are based on UTC (Universal Time Coordinated) and formatted according to RFC3339 (https://www.ietf.org/rfc/rfc3339.txt). The highest precision supported in Omnia Plant Data Platform is 100 nanoseconds (10^-7 s). The format is then "yyyy'-'MM'-'dd'T'HH':'mm':'ss.fffFFFFZ". The API will return the same precision as you find in the data ingested into the platform. 

* If a timeseries only have seconds as the highest precision, the timestamp returned will e.g. be '2019-02-19T15:00:05.000Z'. 
* If a timeseries only have milliseconds (10^-3s) as the highest precision, the timestamp returned will e.g. be '2019-02-19T15:00:05.852Z'
* If a timeseries have microseconds (10^-6s) as the highest precision, the timestamp returned will e.g. be '2019-02-19T15:00:05.852841Z'
* If a timeseries have 100 nanoseconds (10^-7s) as the highest precision, the timestamp returned will e.g. be '2019-02-19T15:00:05.8528416Z'