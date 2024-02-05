# Support for workers based on  Microsoft.NET.Sdk.Worker

The following sample shows a worker app using Microsoft.Identity.Web: [ContosoWorker](https://github.com/AzureAD/microsoft-identity-web/tree/master/tests/DevApps/ContosoWorker). This is like a daemon application in the sense it calls downstream API on behalf of itself (with application permissions)

To create a worker app calling downstream APIs:
- dotnet new worker
- add the authentication in the following way:

  1. 