## General

A customer of Omnia Plant Platform must first create timeseries metadata before we accept a live timeseries data stream, this is to ensure that Omnia don't provide data without metadata. A customer is at least required to include a name on the timeseries being created. 

A timeseries name is not used as a unique identifier, the Omnia Plant Platform automatically assigns a unique identifier (GUID) for each timeseries that remains unchanged throughout the timeseries life cycle. The client can cache this identifier. However, we don't accept timeseries with the same name being linked to the same asset. As an example, on your computer file system you can have files with the same name, but not in the same folder. 

Current timeseries metadata fields:

* **name**: name of the timeseries
* **description**: description of the timeseries
* **step**: whether the timeseries is step or not - true/false. When interpolating between data points, you can assume that for a stepped timeseries each value stays the same until the next measurement.
* **unit**: units of measurement of the timeseries.
* **assetId**: id of the asset this timeseries belongs to (optional free text string field until asset model service is in place - will be subject for change in the future).
* **metadata**: A custom metadata object with key-value pairs (max 17) where the customer can add additional data. 
* **externalId**: id from another (external) system provided by client.

Note: The value of all fields, except _description_, cannot start with whitespace characters.

In addition, when reading timeseries metadata from the Timeseries API, you will also get three system-generated fields:
* **changedTime**: The time when the timeseries metadata object was last changed in Omnia.
* **createdTime**: The time when the timeseries metadata object was created in Omnia.
* **id**: The system-generated unique identifier (GUID) of the timeseries metadata object.

A customer is at least able to get timeseries metadata by the unique identifier, by name or by an external id. The external id is usually an internal system identifier provided by the customer.

The API currently supports the following methods:
* Create a timeseries metadata object (POST)
* Partial update of a timeseries metadata object (PATCH)
* Full update of a timeseries metadata object (PUT)
* Delete a timeseries (soft delete, but you are not allowed to delete a timeseries object with related data points)
* Get one timeseries metadata object
* Get all timeseries metadata objects (a list), or a subset based on selected query parameter

## Search

The API also supports doing wildcard searches on name, unit and description.
The query parameter (timeseries/vX/search/query) searches in both name, unit and description at the same time, and you can then filter it by specifying a wildcard search on name, unit and/or description.

Example:

Timeseries A = [name: _Pressure_Transmitter_, description: _Measuring pressure_, unit: _bar_]

Timeseries B = [name: _Temperature_Transmitter_, description: _Measuring the temperature on pump_, unit: _degC_]

* API request /search/\*Transmitter\* will return Timeseries A and Timeseries B
* API request /search/\*Transmitter\*?description=\*pressure\* will return Timeseries A
* API request /search/\*Measuring\* will return Timeseries A and Timeseries B
* API request /search/\*Measuring\*?unit=deg\* will return Timeseries B

## Paging

When the client asks for a list of timeseries objects in return, the client can optionally specify a limit (integer) that will limit the number of results to retrieve. For timeseries metadata this limit must be between 1 and 1000. 

Example:
The backend database has in total 1000 timeseries metadata objects. The client sets limit = 500 in the first API request. The client will then first retrieve 500 objects and a continuation token. The client must add the continuation token as a query parameter (&continuationToken={token}) in the next request to get the next 500 timeseries metadata objects. In this example, the second response will not contain any continuation token since the database has 1000 objects in total.