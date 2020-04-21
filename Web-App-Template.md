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

To uninstall the template, navigate back to `ProjectTemplates\bin\Debug` and run:

```Shell
dotnet new -u Microsoft.IdentityPlatform.Templates
```
