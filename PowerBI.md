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

- BaseUrl      (Required, Text)             = <https://api.gateway.equinor.com/plant-beta/timeseries/v1.3>
- RangeStart   (Required, DateTime)         = 01.01.2019 00:00:00 (example)
- RangeEnd     (Required, DateTime)         = 31.12.2019 00:00:00 (example)
- ClientID     (Required for SP auth, Text) = Your SP's clientID
- ClientSecret (Required for SP auth, Text) = Your SP's clientSecret
- Resource     (Required for SP auth, Text) = 32f2a909-8a98-4eb8-b22d-1208d9350cb0
- Interval     (Required, Time)             = 0:15:00 (Used as time interval, in this example 15 minutes)
- Aggregates   (Required, Text)             = avg (comma separated list of aggregates to use)

### Functions

#### GetAccessTokenResponse

```M
let
    tenant = "3aa4a235-b6e2-48d5-9195-7fcf05b459b0",
    clientId = #"Client ID",
    clientSecret = #"Client Secret",
    resource = #"Resource",
    tokenUri = "https://login.microsoftonline.com/" & tenant & "/oauth2/token",
    GetAccessTokenResponse = () =>
        let
            accessTokenResponse =
                if(clientId = null) then null
                else if (clientSecret = null) then null
                else Json.Document(Web.Contents(tokenUri, [
                Content = Text.ToBinary(Uri.BuildQueryString([
                    client_id = clientId,
                    client_secret = clientSecret,
                    grant_type = "client_credentials",
                    resource = resource
                ]))
            ]))
        in
            accessTokenResponse
in
    GetAccessTokenResponse
```

#### GetAccessToken

```M
let
    GetAccessToken = () =>
        let
            accessTokenResponse = GetAccessTokenResponse(),
            accessToken = if (accessTokenResponse = null) then null
                else accessTokenResponse[access_token]
        in
            accessToken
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

#### FlattenDatapoints

```M
let
    FlattenDatapoints = (timeseries) =>
    let
        data = timeseries[data],
        datapointsItems = data[items],
        datapoints = List.Combine( // Flatten the lists
            List.Transform(datapointsItems, // Put the id into the datapoints list
                (datapointsItem) => List.Transform(datapointsItem[datapoints],
                    each Record.Combine({[id=datapointsItem[id]], _})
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
    FlattenDatapoints
```

#### GetDatapoints

```M
let
    GetDatapoints = (accessToken, timeseriesId, queryParameters) =>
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
    GetDatapoints
```

#### GetFlattenedDatapoints

```M
let
    GetFlattenedDatapoints = (accessToken, timeseriesId, queryParameters) =>
    let
        // Supporting up to five pages as I don't know how to do recursion in power query
        page1 = GetDatapoints(accessToken, timeseriesId, queryParameters),
        withPage1 = FlattenDatapoints(page1),

        intervals = (#"RangeEnd" - #"RangeStart") / (#"Interval" - Time.From(0)),
        pagesNeeded = Number.RoundUp(intervals / 1000),

        getNextPage = (state, current) =>
        let
            thisPage = state{0}, thisTable = state{1},
            nextPage = if(thisPage = null) then null
                else if(Record.HasFields(thisPage, "continuationToken"))
                    then GetDatapoints(accessToken, timeseriesId,
                        queryParameters & "&continuationToken=" & thisPage[continuationToken])
                else null,
            nextTable = if(nextPage = null) then thisTable
                else Table.Combine({thisTable, FlattenDatapoints(nextPage)}),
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
    GetFlattenedDatapoints
```

#### GetDatapointsRange

```M
let
    GetDatapointsRange = (accessToken, timeseriesId) =>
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
        timeseries = GetFlattenedDatapoints(accessToken, timeseriesId, queryParameters)
    in
        timeseries
in
    GetDatapointsRange
```

#### GetMetadata

```M
let
    GetMetadata = (accessToken, timeseriesId, queryParameters) =>
    let
        baseUrl = #"BaseUrl",
        requestUrl = baseUrl & "/" & Uri.EscapeDataString(timeseriesId) & "?" & queryParameters,
        response = Web.Contents(requestUrl, [
            Headers =
                if (accessToken = null) then []
                else [Authorization = "Bearer " & accessToken]
        ]),
        responseJson = Json.Document(response)
    in
        responseJson
in
    GetMetadata
```

#### EnsureListOfStrings

```M
let
    EnsureListOfStrings = (input, allowedFieldNames) =>
    let
        listOfStrings =
            if Type.Is(Value.Type(input), Table.Type) then
                let
                    validTableColumns = List.Select(allowedFieldNames, each Table.HasColumns(input, {_})),
                    columnNameToUse = List.First(validTableColumns, "id"),
                    listOfStrings = Table.Column(input, columnNameToUse)
                in
                    listOfStrings
            else if Type.Is(Value.Type(input), List.Type) then
                if (List.IsEmpty(input)) then input
                else if (Type.Is(Value.Type(input{0}), Record.Type)) then
                let
                    validFieldNames = List.Select(allowedFieldNames, each Record.HasFields(input{0}, {_})),
                    fieldNameToUse = List.First(validFieldNames, "id"),
                    listOfStrings = List.Transform(input, each Record.Field(_, fieldNameToUse))
                in
                    listOfStrings
                else if (Type.Is(Value.Type(input{0}), type text)) then input
                else {} // Unrecognized type, so we just return an empty list
            else if Type.Is(Value.Type(input), type text) then {input}
            else {} // Unrecognized type, so we just return an empty list
    in
        listOfStrings
in
    EnsureListOfStrings
```

#### GetMetadataFromNames

```M
let
    GetMetadataFromNames = (tagNames) =>
    let
        accessToken = GetAccessToken(),
        tagNames = EnsureListOfStrings(tagNames, {"Name", "name", "NAME"}),
        recordsList = List.Transform(tagNames, (id) =>
            let
                metadata = GetMetadata(accessToken, "", "name=" & Uri.EscapeDataString(id)),
                data = metadata[data],
                items = data[items],
                firstItem = items{0}
            in
                firstItem
        ),
        metadataTable = Table.FromRecords(recordsList)
    in
        metadataTable
in
    GetMetadataFromNames
```

#### GetMetadataFromIDs

```M
let
    GetMetadataFromIDs = (timeseriesIDs) =>
    let
        accessToken = GetAccessToken(),
        timeseriesIDs = EnsureListOfStrings(timeseriesIDs, {"Id", "id", "ID"}),
        recordsList = List.Transform(timeseriesIDs, (id) =>
            let
                metadata = GetMetadata(accessToken, id, ""),
                data = metadata[data],
                items = data[items],
                firstItem = items{0}
            in
                firstItem
        ),
        metadataTable = Table.FromRecords(recordsList)
    in
        metadataTable
in
    GetMetadataFromIDs
```

#### GetDatapointsFromNames

```M
let
    GetDatapointsFromNames = (tagNames) =>
    let
        accessToken = GetAccessToken(),
        tagNames = EnsureListOfStrings(tagNames, {"Name", "name", "NAME"}),
        allDatapoints = Table.Combine(List.Transform(tagNames, (name) =>
            let
                metadata = GetMetadata(accessToken, "", "name=" & Uri.EscapeDataString(name)),
                data = metadata[data],
                items = data[items],
                datapoints =
                    if(List.IsEmpty(items))
                    then {}
                    else Table.AddColumn(GetDatapointsRange(accessToken, items{0}[id]), "name", each name)
            in
                datapoints
        ))
    in
        allDatapoints
in
    GetDatapointsFromNames
```

#### GetDatapointsFromIDs

```M
let
    GetDatapointsFromIDs = (timeseriesIDs) =>
    let
        accessToken = GetAccessToken(),
        timeseriesIDs = EnsureListOfStrings(timeseriesIDs, {"Id", "id", "ID"}),
        allDatapoints = Table.Combine(List.Transform(timeseriesIDs, (timeseriesID) =>
            let
                metadata = GetMetadata(accessToken, timeseriesID, ""),
                data = metadata[data],
                items = data[items],
                datapoints =
                    if(List.IsEmpty(items))
                    then {}
                    else Table.AddColumn(GetDatapointsRange(accessToken, timeseriesID), "name", each items{0}[name])
            in
                datapoints
        ))
    in
        allDatapoints
in
    GetDatapointsFromIDs
```

### Queries

#### Using tag names or timeseries IDs

Using either a hardcoded list of tag names or timeseries IDs, or by getting the list from a different place, you can easily get metadata or datapoints for those.
The functions used here will accept tables, lists of records having the relevant column, and list of strings.

##### Metadata by tag names

```M
let
    exampleList = { "MyTag", "SomeOtherTag", "AndSoOn" },
    metadata = GetMetadataFromNames(exampleList)
in
    metadata
```

##### Metadata by timeseries IDs

```M
let
    exampleList = { "21AF2F6D-DD7A-4270-A8C1-95CA58BEB22D", "B695CB44-5DBC-43CD-8B66-1828CF2185F8" },
    metadata = GetMetadataFromIDs(exampleList)
in
    metadata
```

##### Datapoints by tag names

```M
let
    exampleList = { "MyTag", "SomeOtherTag", "AndSoOn" },
    datapoints = GetDatapointsFromNames(exampleList),
    #"Filtered Rows" = Table.SelectRows(datapoints, each [time] >= RangeStart and [time] < RangeEnd)
in
    #"Filtered Rows"
```

##### Datapoints by timeseries IDs

```M
let
    exampleList = { "21AF2F6D-DD7A-4270-A8C1-95CA58BEB22D", "B695CB44-5DBC-43CD-8B66-1828CF2185F8" },
    datapoints = GetDatapointsFromIDs(exampleList),
    #"Filtered Rows" = Table.SelectRows(datapoints, each [time] >= RangeStart and [time] < RangeEnd)
in
    #"Filtered Rows"
```

## Notes

The ```#"Filtered Rows"``` part is to get support for incremental loading when using Power BI Premium.

Contact the [Omnia Plant Team](mailto:fg_IT.OMNIA.Plant.Team@equinor.com) if you have any questions.
