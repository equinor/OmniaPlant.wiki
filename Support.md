# Do you need help?

The Omnia Industrial IoT team is available Monday to Friday from 08:00 - 16:00 CEST for support, assistance and advisory.
Here is how you can reach out to the team:

* First, check frequently asked questions: https://github.com/equinor/OmniaPlant/wiki/FAQ

* Equinor, use Services@Equinor, Application "OMNIA INDUSTRIAL IOT PLATFORM"

* Externals, create new issues at https://github.com/equinor/OmniaPlant/issues - here you find two templates: 1) Bug report and 2) Improvement proposal.

* Send an e-mail to OmniaIndIoT@equinor.com - If it is a bug, please include a description of the bug, a trace id (if relevant), how to reproduce, expected behavior, screenshots and something about urgency based on your usage. 

## Operational status 
**2021.10.21 1600-1730** *closed*<br/>
Issues in Timeseries API, not responding.

**2021.09.14** *closed*<br/>
A **minor upgrade of Timeseries API backend (timeseries DB)** will be performed after lunch. Clients should not notice, except for a small performance decrease while each of the nodes are restarted.<br/>

**2021.08.31** *closed*<br/>
For the Timeseries API (service) Beta, a hard retention on 1 years will be applied to the Timeseries database.<br/>
The consequence of this is that no data older than 1 years will be kept and made available through Omnia Timeseries API.<br/>
This action does of course not affect timeseries data stored other places, as Timeseries PROD, Data Lake and on premise historians.<br/>

**2021.04.12** *closed*<br/>
**Timeseries API v1.5 shut down.** As Timeseries API v1.6 where introduced one year ago, v1.5 was announced deprecated, according to our API versioning strategy. This shut down will now be effected this week, so all clients need to switch to v1.6.<br/>

**2021.04.12** *closed*<br/>
For the Timeseries API (service) Beta, a hard retention on 2 years will be applied to the Timeseries database.<br/>
The consequence of this is that no data older than 2 years will be kept and made available through Omnia Timeseries API.<br/>
This action does of course not affect timeseries data stored other places, as Timeseries PROD, Data Lake and on premise historians.<br/>

**2021.03.29 1000-1200** *closed*<br/>
Timeseries API, a hotfix will be applied today, you may experience some seconds (1-60) unavailability. Schedule for patch application, TEST ca. 10.00, PROD ca 11.00. <br/>
Ingestion pipeline IMS/historian data PROD, a new version will be deployed during the day. API clients should not be affected, but please keep us informed if you see abnormal behavior.<br/>

**2021.03.22 1200-1400** *closed*<br/>
Issues with dataflow from Snorre A historian, probably caused by IP21 issues. Investigation ongoing.<br/>

**2021.03.11 - 2021.03.18** *closed*<br/>
**Timeseries API where switched over to API and timeseries DB backend in new Azure subscription 2021.03.15 0940**.<br/>
A change in the Timeseries API is planned for **2021.03.15**.<br/>
The change in the API is minor, meaning that consumers should not be affected.<br/>
The change backend is more comprehensive, as we are moving the timeseries database and metadata components from one Azure subscription to another.<br/>
Again, consumers should not be affected, but please let us know if you expect missing data or other unexpected behavior.<br/>

**2021.03.15 0730-0830** *closed*<br/>
Dataflow from some assets Halten/Nord stopped. ASG, HDR, KRID, NOR affected.
Root cause found, data being backfilled.

**2021.02.16 1000 - 2021.02.17 1700** *closed*<br/>
Timeseries API ingest and read disturbed due to networking issues between API frontend and backend.<br/> 
Networking issue fixed 16.02 1400, but a consequence is lag in ingest from data sources (IMS/historians), assumed to be on par 17.02 1200 <br/>

**2021.02.10 - 2021.02.18** *closed*<br/>
A change in the Timeseries API Beta is planned for **2021.02.15**.<br/>
The change in the API is minor, meaning that consumers should not be affected.<br/>
The change backend is more comprehensive, as we are moving the timeseries database and metadata components from one subscription to another.<br/>
Again, consumers should not be affected, but please let us know if you expect missing data or other unexpected behavior.<br/>

**2021.01.04 0800 - 2021.02.15** *closed*<br/>
From some consumers of the Omnia Timeseries API we observe that there are some references to:<br/>
https://omnia.azure-api.net/plant/timeseries/v1.6<br/> 
This URL is not “supported”, and should not be used. Please ensure that your code use this URL:<br/>
https://api.gateway.equinor.com/plant/timeseries/v1.6<br/>

**2020.11.08 0800 - 2020.11.09 0930** *closed*<br/>
One node in timeseries DB not performing as expected, leading to somewhat reduced performance in Timeseries API<br/>

**2020.10.10 1300 - 2020.10.12 1200** *closed*<br/>
Delay in timeseries data ingest from IMS/Historians. Started to catch up 2020.10.11<br/>

**2020.09.29 - 2020.10.05** *closed*<br/>
Dataflow from Peregrino interrupted, this is due to communication issues on asset.<br/>

**2020.09.23 1500 - 2020.09.25** *closed*<br/>
Dataflow Johan Sverdrup randomly interrupted due to issues in data pipelines on plant.<br/>

**2020.09.18 1830 - 2020.09.21 1200** *closed*<br/>
Reduced performance due to issues with one of the nodes in TSDB cluster.<br/>

**2020.09.03 - 2020.09.03** *closed*<br/>
Timeseries DB TEST will be upgraded. Timeseries API BETA performance may be reduced during some periods of day.<br/>

**2020.08.05 - 2020.08.10** *closed*<br/>
Statfjord C dataflow interrupted.<br/>
Random haults in availability for Statfjord C data. This is due to dataflow from plant through historian, investigation ongoing. <br/>

**2020.07.13 - 2020.08.02** *closed* <br/>
Reduced support<br/>
During summer weeks 29-31 the Omnia Industrial IoT team will have reduced manning, and hence reduced support. <br/>
All services and API's shall run and will be monitored, but no extended support as new data, new consumers etc will be delivered through this period. <br/>

**2020.06.22 1400 - 2020.06.23 1545** *closed* <br/>
Dataflow Johan Sverdrup interrupted. <br/>

**2020.06.12 1000 - 2020.06.15 1100** *closed*<br/>
Stability problem time series backend. Response / service level affected. Solution: Backend scale up <br/>

