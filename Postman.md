## Connect to Postman with client credentials (service-to-service using a shared client secret)

* Download and install Postman from https://www.getpostman.com/
* Download and import Environments  [Beta](https://raw.githubusercontent.com/equinor/OmniaPlant/master/.attachments/Omnia%20Timeseries%20Beta.postman_environment.json)
 and [Production](https://raw.githubusercontent.com/equinor/OmniaPlant/master/.attachments/Omnia%20Timeseries%20Production.postman_environment.json)
* Download and import [Omnia Timeseries Collection](https://raw.githubusercontent.com/equinor/OmniaPlant/master/.attachments/Timeseries.postman_collection.json)

* Create a new Environment by clicking the button for managing environments as shown with a red arrow below.

![Screenshot](https://github.com/equinor/OmniaPlant/blob/master/.attachments/manage-environments-postman.JPG)

* In the new environment, add the variables **clientId, clientSecret** and **resource** where current value is the values you have received by the Omnia Plant Team. Press "persist all" and update. 

![Screenshot](https://github.com/equinor/OmniaPlant/blob/master/.attachments/environment-variables-postman.JPG)

* Now, in the upper right corner, make sure you have selected your new environment as marked below.

![Screenshot](https://github.com/equinor/OmniaPlant/blob/master/.attachments/select-environment-postman.JPG)

* Select the "Authorization" tab, select "Bearer Token" as Type and insert {{currentAccessToken}} in the Token field as shown below.

![Screenshot](https://github.com/equinor/OmniaPlant/blob/master/.attachments/auth-token-postman.JPG)

* The last step is to choose an endpoint URL with parameters if necessary (check out api.equinor.com) and then press "Send".


