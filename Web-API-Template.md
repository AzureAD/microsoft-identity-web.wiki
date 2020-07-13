The following animated image shows how you can build the NuGet package containing the project templates for .NET Core, install them locally, and create a new Web API. It also shows the important part of the code. You can open the image in a new tab if you want to get a full resolution image.

![Microsoft Identity Web-2](https://user-images.githubusercontent.com/13203188/81092446-e4d29780-8f00-11ea-993d-b4cea18c8b2e.gif)

## Build the NuGet package containing the .NET Core project template:

```Shell
cd ProjectTemplates
dotnet pack
```

## Installing the templates

```Shell
cd bin
cd Debug
dotnet new -i Microsoft.Identity.Web.ProjectTemplates.0.2.0.nupkg
```

## Use the Web API template

Microsoft identity platform Web API

```Shell
mkdir webapi
cd webapi
dotnet new webapi2 --auth SingleOrg
```

Microsoft identity platform Web API calling Microsoft Graph

```Shell
mkdir webapi-graph
cd webapi-graph
dotnet new webapi2 --auth SingleOrg --calls-graph
```

Microsoft identity platform Web API calling a downstream API

```Shell
mkdir webapi-calls-api
cd webapi-calls-api
dotnet new webapi2 --auth SingleOrg --called-api-url "https://localhost:12345" --called-api-scopes "api://{someguid}/access_as_user"
```



AzureAD B2C B2C

```Shell
mkdir webapi-b2c
cd webapi-b2c
dotnet new webapi2 --auth IndividualB2C
```

## (optional) Uninstall the project templates

```Shell
cd ProjectTemplates
dotnet new -u Microsoft.Identity.Web.ProjectTemplates
