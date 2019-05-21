The Omnia Timeseries API can be used to retrieve aggregated timeseries data points.

To read aggregates the following key parameters have to specified.
* **id**: The unique id of the timeseries you want to query for aggregated data
* **startTime**: Beginning of the period to calculate aggregated data
* **endTime**: End of period to calculate aggregated data
* **aggregateFunction**: Aggregate functions in the processing interval. Available values **[avg, min, max, stddev, count]**
* **processingInterval** (optional): Timespan for which aggregated data are produced based on the specified aggregate function (i.e. interval between returned aggregated values). For example, performing a 10-minute average over the period 12:00 to 12:30 would result in a set of three intervals of processingInterval length, with each interval having a start time of 12:00, 12:10 and 12:20 respectively. All aggregates return a timestamp of the start of the interval. If not given, the aggregation are performed across the entire time period (startTime and endTime).
* **fill** (optional): Determines how to handle processing intervals with no data. Available values **[null, none, forward, linear]**

**Aggregate functions:**
* **Average (AVG):** The average aggregate adds up the values for each processing interval, and divides the sum by the number of values. 
* **Minimum (MIN):** The minimum aggregate retrieves the minimum value within the interval, and returns that value with the timestamp at the start of the processing interval.
* **Maximum (MAX):** The maximum aggregate retrieves the maximum value within the interval, and returns that value with the timestamp at the start of the processing interval.
* **Standard Deviation (STDDEV):** Defined by the formula below. X is each raw value in the interval, Avg(X) is the average of the raw values, and n is the number of raw values in the processing interval.
 
![Screenshot](https://github.com/equinor/OmniaPlant/blob/master/.attachments/stddev.JPG)
* **Count:** The count aggregate retrieves a count of all the raw values within a processing interval.