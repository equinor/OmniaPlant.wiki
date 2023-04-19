## Connect to Postman

* Download and install Postman from https://www.getpostman.com/
* Download and import Environments  [Beta](https://raw.githubusercontent.com/equinor/OmniaPlant/master/.attachments/Omnia%20Timeseries%20Beta.postman_environment.json)
 and [Production](https://raw.githubusercontent.com/equinor/OmniaPlant/master/.attachments/Omnia%20Timeseries%20Production.postman_environment.json)
* Download and import <a href="https://raw.githubusercontent.com/equinor/OmniaPlant/master/.attachments/Omnia%20Timeseries.postman_collection.json" type="application/json" download="postman_collection.json">Omnia Timeseries Collection</a>
* Now, in the upper right corner, make sure you have selected correct Omnia Timeseries environment as shown below. (Beta or Production)
![Screenshot](https://github.com/equinor/OmniaPlant/blob/master/.attachments/environment-selection.png)
* Select the "Authorization" tab on collection "Timeseries", click "Get New Access Token"
* Select from the requests in collection then press "Send".
* You can edit the requests parameters/body or create new ones. Checkout other endpoints in [Equinor API Management](https://api.equinor.com)


### For user impersonation (default)

* Please read [Authenticating by user impersonation without any shared secret (For people with Equinor accounts)](https://github.com/equinor/OmniaPlant/wiki/Authentication-&-Authorization#authenticating-by-user-impersonation-without-any-shared-secret-for-people-with-equinor-accounts)
* Edit Environment by clicking the Environment quick view button in upper right corner and select edit.
* Clear the clientSecret if any

### For service to service

* Please read [Service-to-service using a shared secret](https://github.com/equinor/OmniaPlant/wiki/Authentication-&-Authorization#service-to-service-using-a-shared-secret)
* Edit Environment by clicking the Environment quick view button in upper right corner and select edit.
* Update clientId and clientSecret values in the environment
* Select the "Authorization" tab on collection "Timeseries", add {{clientSecret}} to Client Secret
* Change grant type to Client Credentials