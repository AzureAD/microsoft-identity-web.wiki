# Calling APIs with Managed Identity

Starting from Microsoft.Identity.Web version 2.17.0, your apps can use a managed identity to acquire a security token, call a downstream API (or Microsoft Graph) using managed identity. This works with both system-assigned and user-assigned IDs. If you'd like to learn more about managed identities for Azure resources, [click here](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview).

## Usual daemon app 

In a daemon application, you can call a downstream API on behalf you the client itself with the following code. For details see [daemon console app calling your own API](https://github.com/Azure-Samples/active-directory-dotnetcore-daemon-v2/tree/master/2-Call-OwnApi)

```csharp
﻿// More here ..

// Get the Token acquirer factory instance. By default it reads an appsettings.json
// file if it exists in the same folder as the app (make sure that the 
// "Copy to Output Directory" property of the appsettings.json file is "Copy if newer").
var tokenAcquirerFactory = TokenAcquirerFactory.GetDefaultInstance();

// Create a downstream API service named 'MyApi' which comes loaded with several
// utility methods to make HTTP calls to the DownstreamApi configurations found
// in the "MyWebApi" section of your appsettings.json file.
tokenAcquirerFactory.Services.AddDownstreamApi("MyApi",
    tokenAcquirerFactory.Configuration.GetSection("MyWebApi"));
var sp = tokenAcquirerFactory.Build();

// Extract the downstream API service from the 'tokenAcquirerFactory' service provider.
var api = sp.GetRequiredService<IDownstreamApi>();

// You can use the API service to make direct HTTP calls to your API. Token
// acquisition is handled automatically based on the configurations in your
// appsettings.json file.
var result = await api.GetForAppAsync<IEnumerable<TodoItem>>("MyApi");
Console.WriteLine($"result = {result?.Count()}");
```

the appsettings.json is something like the following:

```json
{
 "AzureAd": {
   "Instance": "https://login.microsoftonline.com/", 
   "TenantId": "[Enter here the tenantID or domain name for your Azure AD tenant]",
   "ClientId": "[Enter here the ClientId for your application]",
   "ClientCredentials": [
    {
       "SourceType": "ClientSecret",
       "ClientSecret": "[Enter here a client secret for your application]"
    }
   ]
    },

    "MyWebApi": {
       "BaseUrl": "https://localhost:44372/",
       "RelativePath": "api/TodoList",
       "RequestAppToken": true,
       "Scopes": [ "[Enter here the scopes for your web API]" ]  // . E.g. 'api://<API_APPLICATION_ID>/.default'
    }
}
```

## Using managed identity

If you want to access an Azure resource using managed identity, the recommended way is to use the Azure SDK. See [DefaultAzureCredentials]() for instance.

If you use managed identity to call your own the downstream API, the API will be called no longer on behalf of the client app, but of the managed identity (associated with the Azure compute (VM, function, etc ..) running the app.
You can specify the managed identity by configuration, or by code, and for a system assigned managed identity, or a user assigned managed identity.

### From the configuration

To Specify to use a managed identity instead of the application itself, change the configuration file like the following:

#### User assigned managed identity

To specify a user assigned managed identity, use the following configuration in the downstream API, or authorization header provider options.


```json
  "AcquireTokenOptions": {
    "ManagedIdentity: {
      "UserAssignedClientId": "GUID-of-the-user-assigned-managed-identity"
    }
  }
```

for instance, our daemon app becomes.

```diff
{
 "AzureAd": {
-   "Instance": "https://login.microsoftonline.com/", 
-   "TenantId": "[Enter here the tenantID or domain name for your Azure AD tenant]",
-   "ClientId": "[Enter here the ClientId for your application]",
-   "ClientCredentials": [
-    {
-       "SourceType": "ClientSecret",
-       "ClientSecret": "[Enter here a client secret for your application]"
-    }
-   ]
    },

    "MyWebApi": {
       "BaseUrl": "https://localhost:44372/",
       "RelativePath": "api/TodoList",
       "RequestAppToken": true,
+      "AcquireTokenOptions": {
+         "ManagedIdentity: {
+             "UserAssignedClientId": "GUID-of-the-user-assigned-managed-identity"
+         }
+       }
       "Scopes": [ "[Enter here the scopes for your web API]" ]  // . E.g. 'api://<API_APPLICATION_ID>/.default'
    }
}
```

the code itself does not change.

#### System assigned managed identity

To use a system assigned managed identity, do the same as above, but don't specify the line with `UserAssignedClientId`:

```json
      "AcquireTokenOptions": {
         "ManagedIdentity: {
         }
       }
```

### Specifying managed identity by code

#### with IDownstreamApi

```diff
var api = sp.GetRequiredService<IDownstreamApi>();
- var result = await api.GetForAppAsync<IEnumerable<TodoItem>>("MyApi"); 
+ var result = await api.GetForAppAsync<IEnumerable<TodoItem>>("MyApi", 
+      options => {
+          options.AcquireTokenOptions = new ()
+          {
+            ManagedIdentity = new() {
+            // UserAssignedClientId = "GUID-of-the-user-assigned-managed-identity" if needed.
+          }
+        }
+      });
Console.WriteLine($"result = {result?.Count()}");
```


#### With IAuthorizationProvider, and Microsoft Graph SDK

You'd do the same when using [IAuthorizationProvider.GetAuthorizationProviderForApp()](https://github.com/AzureAD/microsoft-identity-abstractions-for-dotnet/blob/f3328d9b3527baefb93d1957d82ef3bc529dfa13/src/Microsoft.Identity.Abstractions/DownstreamApi/IAuthorizationHeaderProvider.cs#L48C22-L52).

With MicrosoftGraph, you would use the .WithTokenAcquisitionOptions():

```csharp
var users = await _graphServiceClient.Users.GetAsync(r =>
 {
     r.Options.WithAuthenticationOptions(o =>
     {
         // Specify scopes for the request
         o.Scopes = new string[] { "https://graph.microsoft.com/.default" };

         // Specify the ASP.NET Core authentication scheme if needed (in the case
         // of multiple authentication schemes)
         o.AcquireTokenOptions.ManagedIdentity = new()
         {
           // UserAssignedClientId = "GUID-of-the-user-assigned-managed-identity"
         }
     });
 });
```

