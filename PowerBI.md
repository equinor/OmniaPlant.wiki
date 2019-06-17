# Getting Timeseries data in Power BI

## User-based access

1. Apply for access via [AccessIT](https://accessit.equinor.com/Search/Search?term=Omnia+Plant+Timeseries)
2. If you only have Timeseries Read access (not ReadAll or Admin)
   - Request access to specific tags by contacting Omnia Plant Team

## Service Principal-based access

1. Acquire a service principal with the appropriate access
   - Self-created / pre-existing Service Principal
      1. Request that the SP be added to the appropriate access group
   - Omnia Plant Team created Service Principal
      1. Request a Service Principal with the appropriate access receive it's ClientID+Secret
2. If the service principal only has Timeseries Read access (not ReadAll or Admin)
   - Request access to specific tags by contacting Omnia Plant Team

## Power BI Queries

### Parameters

- BaseUrl      (Required, Text)             = https://api.gateway.equinor.com/plant-beta/timeseries/v1.3
- RangeStart   (Required, DateTime)         = 01.01.2019 00:00:00 (example)
- RangeEnd     (Required, DateTime)         = 31.12.2019 00:00:00 (example)
- ClientID     (Required for SP auth, Text) = Your SP's clientID
- ClientSecret (Required for SP auth, Text) = Your SP's clientSecret
- Resource     (Required for SP auth, Text) = 32f2a909-8a98-4eb8-b22d-1208d9350cb0
- Interval     (Required, Time)             = 0:15:00 (Used as time interval, in this example 15 minutes)
- Aggregates   (Required, Text)             = avg (comma separated list of aggregates to use)

### Functions

#### GetAccessToken

```M
let
    tenant = "3aa4a235-b6e2-48d5-9195-7fcf05b459b0",
    clientId = #"Client ID",
    clientSecret = #"Client Secret",
    resource = #"Resource",
    tokenUri = "https://login.microsoftonline.com/" & tenant & "/oauth2/token",
    GetAccessToken = () =>
        let
            accessTokenResponse = if(clientSecret = null) then null
                else if clientSecret = "" then null
                else Json.Document(Web.Contents(tokenUri, [
                    Content = Text.ToBinary(Uri.BuildQueryString([
                        client_id = clientId,
                        client_secret = clientSecret,
                        grant_type = "client_credentials",
                        resource = resource
                    ]))
                ])),
            accessToken = if(accessTokenResponse = null) then null
                else accessTokenResponse[access_token]
        in
            accessToken //accessTokenResponse
in
    GetAccessToken
```

#### CreateRangeQueryParameters

```M
let
    CreateRangeQueryParameters = (startTime, endTime) =>
    let
        isoDateFormat = "yyyy'-'MM'-'dd'T'HH':'mm':'ss.fffZ",
        startTime = DateTime.ToText(startTime, isoDateFormat),
        endTime = DateTime.ToText(endTime, isoDateFormat),
        queryString = "startTime=" & startTime & "&endTime=" & endTime
    in
        queryString
in
    CreateRangeQueryParameters
```

#### CreateAggregateQueryParameters

```M
let
    CreateAggregateQueryParameters = (aggregates, interval, fill, limit) =>
    let
        aggregates = if Type.Is(Value.Type(aggregates), type text) then Text.Split(aggregates, ",")
            else if Type.Is(Value.Type(aggregates), type list) then aggregates
            else {"avg"},
        interval = if interval = null then "15m" else interval,
        fill = if fill = null then "none" else fill,
        limit = if limit = null then 1000 else limit,
        queryString = Combiner.CombineTextByDelimiter("&")(
                List.Transform(aggregates, (a) => "aggregateFunction=" & a)
            ) &
            "&processingInterval=" & interval & 
            "&fill=" & fill & 
            "&limit=" & Number.ToText(limit)
    in
        queryString
in
    CreateAggregateQueryParameters
```

#### FlattenTimeseries

```M
let
    FlattenTimeseries = (timeseries) =>
    let
        data = timeseries[data],
        datapointsItems = data[items],
        datapoints = List.Combine( // Flatten the lists
            List.Transform(datapointsItems, // Put the id into the datapoints list
                (datapointsItem) => List.Transform(datapointsItem[datapoints], (datapoint) => 
                    Record.AddField(datapoint, "id", datapointsItem[id])
                )
            )
        ),
        aggregateFields = Text.Split(#"Aggregates", ","),
        aggregateFieldTypes = List.Transform(aggregateFields, each {_, type number}),
        allFieldNames = List.Combine({{"id", "time"}, aggregateFields}),
        datapointsTable = Table.TransformColumnTypes(
            Table.FromList(datapoints, each Record.ToList(_), allFieldNames),
            List.Combine({{{"id", type text}, {"time", type datetime}}, aggregateFieldTypes}))
    in
        datapointsTable
in
    FlattenTimeseries
```

#### GetTimeseries

```M
let
    GetTimeseries = (accessToken, timeseriesId, queryParameters) =>
    let
        baseUrl = #"BaseUrl",
        requestUrl = baseUrl & "/" & timeseriesId & "/data/aggregates?" & queryParameters,
        response = Web.Contents(requestUrl, [
            Headers = [
                Authorization = "Bearer " & accessToken
            ]
        ]),
        responseJson = Json.Document(response)
    in
        responseJson
in
    GetTimeseries
```

#### GetFlattenedTimeseries

```M
let
    GetFlattenedTimeseries = (accessToken, timeseriesId, queryParameters) =>
    let
        // Supporting up to five pages as I don't know how to do recursion in power query
        page1 = GetTimeseries(accessToken, timeseriesId, queryParameters),
        withPage1 = FlattenTimeseries(page1),

        intervals = (#"RangeEnd" - #"RangeStart") / (#"Interval" - Time.From(0)),
        pagesNeeded = Number.RoundUp(intervals / 1000),

        getNextPage = (state, current) =>
        let
            thisPage = state{0}, thisTable = state{1},
            nextPage = if(thisPage = null) then null
                else if(Record.HasFields(thisPage, "continuationToken")) 
                    then GetTimeseries(accessToken, timeseriesId, 
                        queryParameters & "&continuationToken=" & thisPage[continuationToken])
                else null,
            nextTable = if(nextPage = null) then thisTable 
                else Table.Combine({thisTable, FlattenTimeseries(nextPage)}),
            result = {nextPage, nextTable}
        in
            result,

        accumulated = List.Accumulate(List.Repeat({null}, pagesNeeded), {page1, withPage1}, getNextPage),
        allPages = if(accumulated{0} = null) then accumulated{1} 
            else if(Record.HasFields(accumulated{0}, "continuationToken")[continuationToken] = null)
                then "All pages were not requested! Limit range or increase interval to fix."
                else accumulated{1}
    in
        allPages
in
    GetFlattenedTimeseries
```

#### GetTimeseriesRange

```M
let
    GetTimeseriesRange = (accessToken, timeseriesId) =>
    let
        startTime = #"RangeStart",
        endTime = #"RangeEnd",
        aggregates = #"Aggregates",
        interval = #"Interval",
        intervalDuration = (interval - Time.From(0)),
        intervalNumber = Duration.TotalSeconds(intervalDuration),
        intervalString = Number.ToText(intervalNumber) & "s",
        rangeQueryParameters = CreateRangeQueryParameters(startTime, endTime),
        aggregateParameters = CreateAggregateQueryParameters(aggregates, intervalString, "none", 1000),
        queryParameters = rangeQueryParameters & "&" & aggregateParameters,
        timeseries = GetFlattenedTimeseries(accessToken, timeseriesId, queryParameters)
    in
        timeseries
in
    GetTimeseriesRange
```

### Queries

### Example query fetching some timeseries

```M
let
    accessToken = GetAccessToken()[access_token],
    Source = Table.Combine({
        GetTimeseriesRange(accessToken, "34d6c129-c6bb-44e3-83b5-5466c3698750"),
        GetTimeseriesRange(accessToken, "8fc2649b-1bad-4e81-8fff-ca43b1dfbf57"),
        GetTimeseriesRange(accessToken, "2aeb597c-defc-4e02-94f6-8a3cb808076d"),
        GetTimeseriesRange(accessToken, "62d60be3-dca7-4c77-b63d-45739cbd1bce"),
        GetTimeseriesRange(accessToken, "647f6c08-22ad-4ae3-9bfc-3c9832885948"),
        GetTimeseriesRange(accessToken, "693d6a3e-bbf3-4b1a-868d-827af2df3152"),
        GetTimeseriesRange(accessToken, "6c5f5cd8-f36a-4210-b3f9-47ee4597ffd6"),
        GetTimeseriesRange(accessToken, "7be7e126-eb48-47b8-acc0-d15be4a5ab91"),
        GetTimeseriesRange(accessToken, "a580db1c-5d40-4e29-a6d9-83bf6c9a6c2c"),
        GetTimeseriesRange(accessToken, "d5ebd30b-b9f7-4726-87b1-d199086823e0"),
        GetTimeseriesRange(accessToken, "d7bb0c1f-4c50-460a-9321-1e7ff4c7015a"),
        GetTimeseriesRange(accessToken, "f58fedab-474c-4b05-938e-79fd88510fb3")
    }),
    #"Filtered Rows" = Table.SelectRows(Source, each [time] >= RangeStart and [time] < RangeEnd)
in
    #"Filtered Rows"
```

## Notes

Omnia Plant Team contact email: fg_IT.OMNIA.Plant.Team@equinor.com
