# Do you need help?

The Omnia Industrial IoT team is available Monday to Friday from 08:00 - 16:00 CEST for support, assistance and advisory.
Here is how you can reach out to the team:

* First, check frequently asked questions: https://github.com/equinor/OmniaPlant/wiki/FAQ

* Equinor, use Services@Equinor, Application "OMNIA INDUSTRIAL IOT PLATFORM"

* Externals, create new issues at https://github.com/equinor/OmniaPlant/issues - here you find two templates: 1) Bug report and 2) Improvement proposal.

* Send an e-mail to fg_IT.OMNIA.Plant.Team@equinor.com - If it is a bug, please include a description of the bug, a trace id (if relevant), how to reproduce, expected behavior, screenshots and something about urgency based on your usage. 

## Operational status 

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

**2020.06.02 0300 - 2020.06.02 1400** *closed* <br/>
Lag in dataflow from historian/IMS for some assets<br/>

**2020.05.16 1000 - 2020.05.15 1400** *closed* <br/>
No dataflow from Gullfaks A, Troll B and Grane. Reason: Source (historian) unavailable. <br/>

**2020.04.14 0730 - 2020.04.16 0900** *closed*  <br/>
Data export to Omnia Timeseries for Heidrun, Åsagard A/B, Kristin and Norne lagging. <br/>

**2020.03.02 0730 - 0850** *closed* <br/>
Timeseries API connections issues. 
Error found, root cause investigation still on-going (see 2020.02.16).

**2020.02.16 1200 - 2020.02.17** *closed* <br/>
Timeseries API connections issues. Will be investigated 2020.02.18 0800.  

**2020.02.05 2000 - 2020.02.06 0700** *closed*<br/>
Export of timeseries from historians (IP21/PI) haulted. Export and backfill restarted at 0700, gaps should be filled for most assets at 0930. 

**2020.02.01 - 2020.02.03 0900** *closed* <br/>
Scaling issues in Timeseries API, would result in some errors for consumers querying for data. Mitigated by scaling up service at 0900.

