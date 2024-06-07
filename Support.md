# Do you need help?

The Omnia Industrial IoT team is available Monday to Friday from 08:00 - 16:00 CEST for support, assistance and advisory.
Here is how you can reach out to the team:

* First, check frequently asked questions: https://github.com/equinor/OmniaPlant/wiki/FAQ

* Equinor, use Services@Equinor, Application "OMNIA INDUSTRIAL IOT PLATFORM"

* Externals, create new issues at https://github.com/equinor/OmniaPlant/issues - here you find two templates: 1) Bug report and 2) Improvement proposal.

* Send an e-mail to OmniaIndIoT@equinor.com - If it is a bug, please include a description of the bug, a trace id (if relevant), how to reproduce, expected behavior, screenshots and something about urgency based on your usage. 

## Operational status 
**2024.04.02** *closed*<br/>
Issues with dataflow from many facilities since 29.03. Issue on sources, now fixed.<br/>

**2024.02.13 - 2024.02.15 Omnia Timeseries, PROD (GA - General Availability) release** <br/>
During the last weeks/months the Omnia Industrial IoT team has "tightened" the platform with regards to security. This, along with some new functionality, will be applied to our PROD environment through releases of the components that Omnia Timeseries consist of, API and other backend services. This will start Tuesday February 13th, and continue through the week. Shorter outages may occur, assumed to be seconds/minutes rather than hours. <br/>

**2023.11.06** *closed*<br/>
Issues with dataflow from many facilities since 04.11, will be investigated.<br/>

**2023.10.16** *closed*<br/>
Omnia Timeseries API unavailable since 20231014 afternoon.<br> Error fixed 20231016 0740.<br/>

**2023.08.18** *closed*<br/>
Dataflow from Snorre A temporarily on pause. This is due to a change on IP21, enforcing a need for time consuming updates on Omnia metadata / indexes. <br> Data pipelines re-established and data from Snorre A up to date 22.08 15:00.<br/>


**2023.06.19** *closed*<br/>
A minor version release of Timeseries API (prod) will be deployed Monday March 20th after lunch. The clients should not notice any disturbance, nor no change in behavior due to the change. The main new feature in this version is improved caching of "latest" values.<br/>

**2023.03.17** *closed*<br/>
A minor version release of Timeseries API (prod) will be deployed Monday March 20th after lunch. The clients should not notice any disturbance, nor no change in behavior due to the change.<br/>

**2022.11.29 1100** *closed*<br/>
A **minor upgrade of Timeseries API backend (timeseries DB)** will be performed after lunch. Clients should not notice, except for a small performance decrease while each of the nodes are restarted.<br/>

**2022.08.29** *closed*<br/>
A minor version 1.7.7 of Timeseries API (prod) will be deployed Tuesday Aug 30th after lunch. The clients should notice only minor disturbance and no change in behavior due to the change.<br/>

**2022.08.15** *closed*<br/>
**Timeseries API v1.6 sunset.** 
Timeseries API v1.6 (test and prod) will be removed / made unavailable from week 34.2022. Current supported version is 1.7, all consumers should be on this version now.<br/>

**2022.06.28**  *closed*<br/>
A minor version 1.7.6 of Timeseries API (prod) will be deployed Wednesday June 28th after lunch. The clients should notice only minor disturbance and no change in behavior due to the change.<br/>

**2022.06.01** *closed*<br/>
A minor version 1.7.5 of Timeseries API (prod) will be deployed Wednesday June 1st after lunch. The clients should notice only minor disturbance and no change in behavior due to the change.<br/>

**2022.05.18 1100** *closed*<br/>
A **minor upgrade of Timeseries API backend (timeseries DB)** will be performed after lunch. Clients should not notice, except for a small performance decrease while each of the nodes are restarted.<br/>

**2022.04.29 0100 - 1100** *closed*<br/>
Issues with dataflow from on-premise historian to Omnia for several assets.<br/>

**2022.03.31** *closed*<br/>
A minor version 1.7.4 of Timeseries API (prod) will be deployed Thursday March 31st after lunch. Version 1.7 and 1.6 are based on same backend, the clients should notice only minor disturbance and no change in behavior due to the change.<br/>

**2022.02.22** *closed*<br/>
A minor version 1.7.3 of Timeseries API (prod) will be deployed Tuesday February 22nd after lunch. Version 1.7 and 1.6 are based on same backend, the clients should notice only minor disturbance and no change in behavior due to the change.<br/>

**2022.02.01 - 2022.02.02** *closed*<br/>
A minor version 1.7.2 of Timeseries API (prod) will be deployed Wednesday 2nd February before lunch. Version 1.7 and 1.6 are based on same backend, but the clients should notice only minor disturbance and no change in behavior due to the change.<br/>
Unfortunately we had some issues restarting API service after deploy, so API was out of service 0930-1050, we apologize for any inconveniences.<br/>

**2021.11.30** *closed*<br/>
A minor version 1.7.1 of Timeseries API (prod) will be deployed Tuesday Dec 12th before lunch. Version 1.7 and 1.6 are based on same backend, but the clients should notice only minor disturbance and no change in behavior due to the change.<br/>

**2021.11.23** *closed*<br/>
A **minor upgrade of Timeseries API backend (timeseries DB)** will be performed before lunch. Clients should not notice, except for a small performance decrease while each of the nodes are restarted.<br/>

**2021.10.26** *closed*<br/>
A **minor upgrade of Timeseries API Beta backend (timeseries DB)** will be performed before lunch. Clients should not notice, except for a small performance decrease while each of the nodes are restarted.<br/>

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


