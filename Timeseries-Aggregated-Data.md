The Omnia Timeseries API can be used to retrieve aggregated timeseries data points.
To read aggregates the following key parameters have to be specified.

* **id**: The unique id of the timeseries you want to query for aggregated data.
* **startTime**: Beginning of the period to calculate aggregated data.
* **endTime**: End of the period to calculate aggregated data.
* **aggregateFunction**: Type of aggregation function to be executed. Available values **[avg, min, max, stddev, count]** - scroll down for details.
* **processingInterval** (optional): Timespan for which aggregated data are produced based on the specified aggregate function (i.e. interval between returned aggregated values). For example, performing a 10-minute average over the period 12:00 to 12:30 would result in a set of three intervals of processingInterval length, with each interval having a start time of 12:00, 12:10 and 12:20 respectively. All aggregates return a timestamp of the start of the interval. If not given, the aggregation are performed across the entire time period (startTime and endTime). Valid values are 1s, 5m, 10h, 20d etc. The interval will start at default time boundaries regardless of the specified startTime. E.g. daily aggregates will start at midnight, hourly aggregates will start at start of an hour etc.
* **fill** (optional): Determines how to handle processing intervals with no data. Available values **[null, none, forward, linear]** - scroll down for details.

## Aggregate functions
The API supports multiple simultaneous aggregate functions in one API request. The response body will then contain each aggregated value with the start of the processing interval as timestamp.
* **Average (AVG):** The average aggregate adds up the values for each processing interval, and divides the sum by the number of values. 
* **Median:** The median aggregate uses T-Digest to obtain the estimated median of the given data set. 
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
When requesting aggregated data you can apply a status filter. Filtering on e.g. status = 192 means that only values with that status will be included in the aggregation. Filtering on status have an effect on performance, so expect that using this filter imposes longer response time from API.

## Cached Aggregates (new March 2024)

To speed up requests that ask for aggregates, there is support for a prepared aggregate cache for the [Get aggregated data](https://api.equinor.com/api-details#api=Timeseries-api-v1-7&operation=GetAggregatedData) endpoint. We generate cached aggregate types "count", "first", "last", "max", "min" and "sum", which are used to generate "avg" and "stddev" on the fly, whenever requested.

The typical use case is frontend tools displaying data for a longer period, or consumers fetching aggreated for other purpose.

***
**Known issues/limitations:**
* [GetMultipleData](https://api.equinor.com/api-details#api=Timeseries-api-v1-7&operation=GetMultipleData) endpoint does not currently support aggregate cache
* Processing interval “60m” cannot be used to trigger or modify cache. Use “1h” for the time being
* Median aggregate type is not supported
* Use of fill parameter is not supported
***

**To trigger storing of cache, you need to:**
* Use a supported processing interval of 5 minutes (“5m”), 15 minutes (“15m”) or 1 hour (“1h”)
* Use a request header with key/name “useAggregateCache” and value “true”
* Ensure startTime and endTime contains “Z” at the end, to indicate UTC time
* Ensure startTime and endTime aligns with chosen processing interval, ie. “5m” aligns with startTime 2023-01-01T08:00:00Z and endTime 2023-01-01T09:00:00Z. But if startTime instead is 2023-01-01T08:01:00Z it does not align
* Don’t use “fill” parameter (or set request header key/name “fill” and value “None”)
* Dont use median aggregate function/type
* Run the same query 3 times to ensure that the tag will be cached on-demand, for the given timespan
* To verify if cache was triggered, add request header with key/name “debug” and value “true”. Remove it after you have verified that your queries hit the cache, to avoid getting it in the request response every time

***

**To expand timeframe of already existing cache entry, you need to:**
* Follow the same conditions as above for triggering storing of cache, and also
* Use the same query and timeseries id (tag id)
* Adjust processing interval to be “5m”, “15m” or “1h”, if query was using another interval
* Adjust startTime and/or endTime to expand time window. Make sure that the new expanded time window aligns with the chosen processing interval
* No need to run query 3 times, one time is enough
* If you were using “debug=true” and you see “aggregateCache:true” in the response, the expansion of the cache entry should have been successful
* Now you can start using the expanded cache interval, also with whichever processing interval you were using before (ie. “30m”)

***

**To otherwise use already existing cache entries, you need to:**
* Use a query with same timeseries id (tag id) as was already cached
* Ensure processingInterval is correctly used, as explained above
* Ensure startTime and endTime aligns with chosen processing interval (ie. "30m")
* Adjust timeframe to the whole cached timespan, or use a smaller time interval that also aligns with the processing interval
* Adjust number of aggregateFunction request header values, as you see fit, ie. `&aggregateFunction=avg&aggregateFunction=count` to get both "avg" and "count" aggregates back (regardless of how you triggered the cache earlier)
***

**Example: Create aggregate cache for a given tag**  
Run the following request 3 times
```
{{api}}/:timeseriesId/data/aggregates?aggregateFunction=avg&startTime=2024-05-04T04:00:00Z&limit=100000&useAggregateCache=true&processingInterval=1h&endTime=2024-05-04T10:00:00Z?debug=true
```

When running the same request again, the cache will again be used.

If you modify the timeframe to a supported, smaller time interval, the same cache entries will still be used,
here increasing startTime with 1 hour and decreasing endTime with 1 hour
```
{{api}}/:timeseriesId/data/aggregates?aggregateFunction=avg&startTime=2024-05-04T05:00:00Z&limit=100000&useAggregateCache=true&processingInterval=1h&endTime=2024-05-04T09:00:00Z?debug=true
```

***

**Example: Expanding timespan of existing cache entry**

Assuming cache entry already exists and that we were using the cache with processing interval "30m"
```
{{api}}/:timeseriesId/data/aggregates?aggregateFunction=avg&startTime=2024-05-04T04:00:00Z&limit=100000&useAggregateCache=true&processingInterval=30m&endTime=2024-05-04T10:00:00Z?debug=true
```

Since "30m" is not among base intervals "5m", "15m" or "1h", we need to change to one of these to be able to expand the cache.
Let's use "1h" and adjust the startTime by 1 hour back.
```
{{api}}/:timeseriesId/data/aggregates?aggregateFunction=avg&startTime=2024-05-04T03:00:00Z&limit=100000&useAggregateCache=true&processingInterval=1h&endTime=2024-05-04T10:00:00Z?debug=true
```

Now, let's go back to using the initial processing interval we were using (or wanted to use - this may be improved/simplified later on).
Note how we have now switched back to processing interval "30m" and using the expanded cache timeframe.
```
{{api}}/:timeseriesId/data/aggregates?aggregateFunction=avg&startTime=2024-05-04T03:00:00Z&limit=100000&useAggregateCache=true&processingInterval=30m&endTime=2024-05-04T10:00:00Z?debug=true
```

***

**Other notes**  
If the request is within one week from today, the cache will be live and prepare all new aggregates on the fly for the cache, so that cache will be ready for later requests with same interval.