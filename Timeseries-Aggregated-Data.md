The Omnia Timeseries API can be used to retrieve aggregated timeseries data points.
To read aggregates the following key parameters have to be specified.

* **id**: The unique id of the timeseries you want to query for aggregated data.
* **startTime**: Beginning of the period to calculate aggregated data.
* **endTime**: End of the period to calculate aggregated data.
* **aggregateFunction**: Type of aggregation function to be executed. Available values **[avg, min, max, stddev, count]** - scroll down for details.
* **processingInterval** (optional): Timespan for which aggregated data are produced based on the specified aggregate function (i.e. interval between returned aggregated values). For example, performing a 10-minute average over the period 12:00 to 12:30 would result in a set of three intervals of processingInterval length, with each interval having a start time of 12:00, 12:10 and 12:20 respectively. All aggregates return a timestamp of the start of the interval. If not given, the aggregation are performed across the entire time period (startTime and endTime). Valid values are 1s, 5m, 10h, 20d etc. The interval will start at default time boundaries regardless of the specified startTime. E.g. daily aggregates will start at midnight, hourly aggregates will start at start of an hour etc.
* **fill** (optional): Determines how to handle processing intervals with no data. Available values **[null, none, forward, linear]** - scroll down for details.

**Aggregate functions:**\
The API supports multiple simultaneous aggregate functions in one API request. The response body will then contain each aggregated value with the start of the processing interval as timestamp.
* **Average (AVG):** The average aggregate adds up the values for each processing interval, and divides the sum by the number of values. 
* **Minimum (MIN):** The minimum aggregate retrieves the minimum value within the processing interval, and returns that value with the timestamp at the start of the processing interval.
* **Maximum (MAX):** The maximum aggregate retrieves the maximum value within the processing interval, and returns that value with the timestamp at the start of the processing interval.
* **Standard Deviation (STDDEV):** Defined by the formula below. _X_ is each raw value in the processing interval, _Avg(X_) is the average of the raw values, and _n_ is the number of raw values in the processing interval.
 
![Screenshot](https://github.com/equinor/OmniaPlant/blob/master/.attachments/stddev.JPG)
* **Count:** The count aggregate retrieves a count of all the raw values within a processing interval.

**Fill:**\
By default, a processing interval with no data will report null as its value in the response. The fill parameter can be used to change the returned value for processing intervals with no data. 
* **linear:** Returns the results of [linear interpolation](https://en.wikipedia.org/wiki/Linear_interpolation) for processing intervals with no data. 
* **none:** Returns no timestamp and no value for processing intervals with no data.
* **null:** Returns null for processing intervals with no data, but returns a timestamp (default behavior)
* **forward:** Returns the value from the previous processing interval for intervals with no data.

**Status:**\
When requesting aggregated data you can apply a status filter. Filtering on e.g. status = 192 means that only values with that status will be included in the aggregation.