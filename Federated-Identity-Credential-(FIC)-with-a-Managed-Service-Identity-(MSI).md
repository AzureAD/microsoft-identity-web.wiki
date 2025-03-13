# Motivation

Federated Identity Credentials provide a way to avoid managing secrets or certificates. In this case, you will rely on Managed Identity to issue a credential. 

Note that you should use [Managed Identity](https://github.com/AzureAD/microsoft-identity-web/wiki/Calling-APIs-with-Managed-Identity) directly to call APIs on behalf of service principals (i.e. service to service authentication). Managed Identity doesn't involve secrets / certificates or any other type of credential.

However, using Managed Identity directly is limited to service to service auth and is single tenanted! To bypass these limitations, you can use Managed Identity to issue a federated credential, which you then use in your web app, web api or multi-tenant daemon app, e.g. by replacing the certificate credential.



# Setup 

This guide assumes you have setup a Federated Identity Credential with Managed Identity, as per the [Entra docs](https://learn.microsoft.com/entra/workload-id/workload-identity-federation-config-app-trust-managed-identity?tabs=microsoft-entra-admin-center )

You then configure your credential in your `appsettings.json` file. Here’s a sample configuration:

     ```json
     {
       "AzureAd": {
         "Instance": "https://login.microsoftonline.com/",
         "TenantId": "your-tenant-id",
         "ClientId": "your-client-id",
         "ClientCredentials": [
           {
             "SourceType": "SignedAssertionFromManagedIdentity",
             "ManagedIdentityClientId": "your-managed-identity-client-id"
             "TokenExchangeUrl": "api://AzureADTokenExchange" // optional, it defaults api://AzureADTokenExchange, change for other clouds
           }
         ]
       }
     }
     ```



