## Connect to Postman

* Download and install Postman from https://www.getpostman.com/
* Download and import Environments  [Beta](https://raw.githubusercontent.com/equinor/OmniaPlant/master/.attachments/Omnia%20Timeseries%20Beta.postman_environment.json)
 and [Production](https://raw.githubusercontent.com/equinor/OmniaPlant/master/.attachments/Omnia%20Timeseries%20Production.postman_environment.json)
* Download and import [Omnia Timeseries Collection](https://raw.githubusercontent.com/equinor/OmniaPlant/master/.attachments/Timeseries.postman_collection.json)
* Edit Environment by clicking the Environment quick view button in upper right corner and select edit.
* Now, in the upper right corner, make sure you have selected correct Omnia Timeseries environment as marked below.
![Screenshot](https://github.com/equinor/OmniaPlant/blob/master/.attachments/select-environment-postman.JPG)
* Select the "Authorization" tab on collection "Timeseries", click "Get New Access Token"
* The last step is to choose an endpoint URL with parameters if necessary (check out api.equinor.com) and then press "Send".


### For impersonation

* Clear the clientSecret if any

### For service to service

* Update clientId and clientSecret values in the environment