# How to connect to the Omnia Timeseries API using Postman and client credentials with shared secret

## Connect to Postman with client credentials (service-to-service using a shared client secret)

* Download and install Postman from https://www.getpostman.com/
* Create a new collection and a GET request in Postman
* In the "Pre-request Script" tab, paste in the script located here: https://github.com/equinor/OmniaPlant/blob/master/Postman/pre-request-script.md

![Screenshot](https://github.com/equinor/OmniaPlant/blob/master/.attachments/pre-request-script-postman.JPG)

* Create a new Environment by clicking the button for managing environments as shown with a red arrow below.

![Screenshot](https://github.com/equinor/OmniaPlant/blob/master/.attachments/manage-environments-postman.JPG)

* In the new environment, add the variables **clientId, clientSecret** and **resource** where current value is the values you have received by the Omnia Plant Team. Press "persist all" and update. 

![Screenshot](https://github.com/equinor/OmniaPlant/blob/master/.attachments/environment-variables-postman.JPG)

* Now, in the upper right corner, make sure you have selected your new environment as marked below.

![Screenshot](https://github.com/equinor/OmniaPlant/blob/master/.attachments/select-environment-postman.JPG)

* Select the "Authorization" tab, select "Bearer Token" as Type and insert {{currentAccessToken}} in the Token field as shown below.

![Screenshot](https://github.com/equinor/OmniaPlant/blob/master/.attachments/auth-token-postman.JPG)

* The last step is to choose an endpoint URL with parameters if necessary (check out api.equinor.com) and then press "Send".

## Connect to Postman with Authorization code (user impersonation)

* Download and install Postman from https://www.getpostman.com/
* Create a new collection and a GET request in Postman
* Create a new Environment by clicking the button for managing environments as shown with a red arrow below.

![Screenshot](https://github.com/equinor/OmniaPlant/blob/master/.attachments/manage-environments-postman.JPG)

* In the new environment, add the variables below and press persist all and update.
  * callbackUrl = https://www.getpostman.com/oauth2/callback/
  * tenant = 3aa4a235-b6e2-48d5-9195-7fcf05b459b0
  * resource = 141369bd-3dca-4b55-825b-56ad4a69b1fc (Omnia Timeseries API in PROD) or 32f2a909-8a98-4eb8-b22d-1208d9350cb0 (Omnia Timeseries API in Beta/Test)
  * clientId = See Ids (public client for beta and prod) at https://github.com/equinor/OmniaPlant/wiki/Authentication-&-Authorization#authenticating-by-user-impersonation-without-any-shared-secret-for-people-with-equinor-accounts
  * apiBaseUrl = https://api.gateway.equinor.com

* Select the "Authorization" tab, select "OAuth 2.0" and press the "Get New Access Token" button. Fill in the details below and press "Request Token" button.
  * Callback URL = {{callbackUrl}}
  * Auth URL = https://login.microsoftonline.com/3aa4a235-b6e2-48d5-9195-7fcf05b459b0/oauth2/authorize?resource={{resource}}
  * Access Token URL = https://login.microsoftonline.com/3aa4a235-b6e2-48d5-9195-7fcf05b459b0/oauth2/token
  * Client ID = {{clientId}}

![Screenshot](https://github.com/equinor/OmniaPlant/blob/master/.attachments/auth-code-token-postmanJPG.JPG)

* Provide your user credentials in the login window, authenticate to get the token and then press "Use Token" button.
* Enter a valid endpoint URI (e.g. https://api.gateway.equinor.com/plant-beta/timeseries/v1.4?limit=2) and press SEND. 