## Build the NuGet package containing the .NET Core template:

```Shell
cd ProjectTemplates
msbuild /t:pack
```

Install the template:
```Shell
cd bin
cd Debug
dotnet new -i Microsoft.Identity.Web.ProjectTemplates.0.1.0.nupkg
```

## Test the mvc template:
```Shell
mkdir mvc2
cd test
dotnet new mvc2 --auth SingleOrg
msbuild 
```

You can also test:
- A multi-tenant web apps:
  ```Shell
  dotnet new mvc2 --auth MultiOrg
  ```

- An Azure AD B2C web app:
  ```Shell
  dotnet new mvc2 --auth IndividualB2C
  ```

## Test the razor template:

Test Razor web app (Microsoft identity platform, Razor, Multiple Orgs)

```Shell
mkdir webapp-multi-org
cd webapp-multi-org
dotnet new webapp2 --auth MultiOrg
msbuild
```

REM Test Web app (Azure AD B2C)

```Shell
echo " Test Web app Razor, Azure AD B2C)"
mkdir webapp-b2c
cd webapp-b2c
dotnet new webapp2 --auth  IndividualB2C
msbuild
cd ..
```

## To uninstall the templates

Navigate back to `ProjectTemplates\bin\Debug` and run:

```Shell
dotnet new -u Microsoft.Identity.Web.ProjectTemplates
```
