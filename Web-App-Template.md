## Build the NuGet package containing the .NET Core template:

```Shell
cd ProjectTemplates
msbuild /t:restore
msbuild /t:pack
```
## Install the templates in dotnet core
```Shell
cd bin
cd Debug
dotnet new -i Microsoft.Identity.Web.ProjectTemplates.0.1.0.nupkg
```

## Use the Web app MVC template

Web MVC app (Microsoft identity platform, Single Org)

```Shell
mkdir mvcwebapp
cd mvcwebapp
dotnet new mvc2 --auth SingleOrg
msbuild
dotnet run
```

Web MVC app (Microsoft identity platform, Multiple Orgs)

```Shell
mkdir mvcwebapp-multi-org
cd mvcwebapp-multi-org
dotnet new mvc2 --auth MultiOrg
msbuild
dotnet run
```

Web MVC app (Azure AD B2C)

```Shell
mkdir mvcwebapp-b2c
cd mvcwebapp-b2c
dotnet new mvc2 --auth  IndividualB2C
msbuild
dotnet run
```

## Use the Web app Razor template

Razor Web app (Microsoft identity platform, Single Org)

```Shell
mkdir webapp
cd webapp
dotnet new webapp2 --auth SingleOrg
msbuild
dotnet run
```

Razor Web app (Microsoft identity platform, Multiple Orgs)"

```Shell
mkdir webapp-multi-org
cd webapp-multi-org
dotnet new webapp2 --auth MultiOrg
msbuild
dotnet run
```

Razor Web app Azure AD B2C

```Shell
mkdir webapp-b2c
cd webapp-b2c
dotnet new webapp2 --auth  IndividualB2C
msbuild
dotnet run
```

## (optional) Uninstall the templates

Navigate back to `ProjectTemplates\bin\Debug` and run:

```Shell
dotnet new -u Microsoft.Identity.Web.ProjectTemplates
```
