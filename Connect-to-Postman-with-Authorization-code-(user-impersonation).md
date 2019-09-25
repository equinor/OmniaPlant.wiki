# Connect to Postman with Authorization code (user impersonation)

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