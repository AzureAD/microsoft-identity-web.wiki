## Build the NuGet package containing the .NET Core project template:

```Shell
cd ProjectTemplates
msbuild /t:restore
msbuild /t:pack
```

## Installing the templates

```Shell
cd bin
cd Debug
dotnet new -i Microsoft.Identity.Web.ProjectTemplates.0.1.0.nupkg
```

## Use the Web API template

Microsoft identity platform Web API

```Shell
mkdir webapi
cd webapi
dotnet new webapi2 --auth SingleOrg
msbuild
cd ..
```

AzureAD B2C B2C

```Shell
mkdir webapi-b2c
cd webapi-b2c
dotnet new webapi2 --auth IndividualB2C
msbuild
cd ..
```

## (optional) Uninstall the project templates

```Shell
cd ..
dotnet new -u Microsoft.Identity.Web.ProjectTemplates
cd ..
cd ..
```



Build the NuGet package containing the .NET Core template:

```Shell
cd ProjectTemplates
msbuild /t:pack
```

Install the template:
```Shell
cd bin
cd Debug
dotnet new -i Microsoft.IdentityPlatform.Templates.0.1.0.nupkg
```

Test the template:
```Shell
mkdir test
cd test
dotnet new webapi2 --auth SingleOrg
msbuild 
```

You can also test B2C:
```Shell
dotnet new webapi2 --auth IndividualB2C
```

To uninstall the template, navigate back to `ProjectTemplates\bin\Debug` and run:

```Shell
dotnet new -u Microsoft.IdentityPlatform.Templates
```
