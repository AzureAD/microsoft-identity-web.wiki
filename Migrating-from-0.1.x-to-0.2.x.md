# Migrating from Microsoft identity web 0.1.x to Microsoft identity web 2.x

Microsoft.Identity.Web will be used by the ASP.NET Core templates and will replace, in .NET 5.0, the AzureAD.UI and AzureADB2C.UI assemblies that are released with ASP.NET Core 3.1. Because of this, we re aligned the naming of the extension methods to be closer to what other Identity providers offer (for instance they have AddAuthentication().AddGoogle(), etc ...

Therefore Microsoft.Identity.Web 0.2.0 is considered as a new (preview) major version of Microsoft.Identity.Web and has a few breaking changes explained below.



## Breaking changes

## Changes

### .NET 5.0

Microsoft.Identity.Web now supports .NET 5.0 in addition to .NET 3.1. The templates were also updated

### New features of the Web app and Web APIs project templates

the Web app and Web APIs project templates now support additional options to generate web apps and web api that call Microsoft Graph or another API:

#### To call Microsoft Graph

This is only possible for Azure AD applications (not B2C applications)

```Shell
dotnet new mvc2|webapp2|webapi2 --auth SingleOrg --calls-graph [--called-api-scopes "user.read"]
```
 
#### To call another API

This works both for Azure AD and B2C applications:

```Shell
dotnet new mvc2|webapp2|webapi2 --auth SingleOrg --called-api-url https://localhost:12345 --called-api-scopes "api://{somGuid}/user_impersonation"
```
