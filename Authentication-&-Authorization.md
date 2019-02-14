The Timeseries API uses Azure AD 1.0 endpoint as identity provider which means that Azure AD is responsible to verify the identity of users and applications and issue access tokens upon successful authentication. More documentation on Azure AD is found here: https://docs.microsoft.com/en-us/azure/active-directory/develop/v1-overview

The Azure Active Directory Authentication Library (ADAL) v1.0 enables developers to authenticate users and applications to Omnia, and obtain tokens for using the Omnia Timeseries API. 

* An overview of Microsoft-supported ADAL client libraries is found here: https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-authentication-libraries
* A token can also be obtained through Azure AD Rest API, and therefore no need for extra software libraries. Example of service-to-service request: https://docs.microsoft.com/en-us/azure/active-directory/develop/v1-oauth2-client-creds-grant-flow#service-to-service-access-token-request 

The access token received from Azure AD has an expiration date, and it is the client's responsibility to renew the token before the token expires. 

The overall process
1. Customers will be registered in Omnia Plant Platform and be assigned the appropriate roles and API permissions.
2. A customer can have one or many client applications that want to access the API, and each client application will be registered in Omnia Plant Platform and automatically be assigned a client id and client secret. These credentials will be provided to the customer in a secure channel, and the customer must take necessary actions to secure the secret in their application.
3. The customer client application must ask for an access token from Azure AD by providing the client id, secret and resource id of the Timeseries API.
4. The access token must be included in the Authorization header when sending requests to the Timeseries API.
5. The Omnia Plant Platform will check this access token to make sure the client is allowed to perform the requested operation.
