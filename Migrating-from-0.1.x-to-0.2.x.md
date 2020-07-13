[WORK IN PROGRESS - NOT READY FOR REVIEW]

# Migrating from Microsoft Identity Web 0.1.x to Microsoft Identity Web 2.x

Microsoft.Identity.Web will be used by the ASP.NET Core templates and will replace, in .NET 5.0, the AzureAD.UI and AzureADB2C.UI assemblies that are released with ASP.NET Core 3.1. Because of this, we agreed with the ASP.NET Core team to align the naming of the extension methods to be closer to what other Identity providers offer (for instance they have AddAuthentication().AddGoogle(), etc ...

The ASP.NET Core team also provided great feedback on how to improve Microsoft.Identity.Web, so that it's more efficient and more resilient.

Therefore Microsoft.Identity.Web 0.2.0 is considered as a new (preview) major version of Microsoft.Identity.Web and has a few breaking changes explained below.

## Breaking changes

`IServiceCollection` and `AuthenticationBuilder` extension methods were renamed but we provided migration aid. For instance when we migrated the Web API tutorial, we just updated the NuGet package from 0.1.5 to 0.2.0, and got a warning that `AddProtectedWebApi` was obsolete, and guiding you to which method to use (this document). Note that the obsolete attributes don't provoke errors, but you should migrate as soon as you can, because we'd remove the original methods for GA (1.0.0)

![image](https://user-images.githubusercontent.com/13203188/87329890-058a1f80-c538-11ea-9a2a-2726d722c27a.png)

Here are the methods that were renamed

<table>
<tr>
<td>0.1.x</td>
<td>0.2.x</td>
</tr>

<tr>
<td>

```CSharp
services.AddSignIn(Configuration);
```

</td>
<td>

```CSharp
services.AddMicrosoftWebAppAuthentication(Configuration);
```

or

```CSharp
services.AddAuthentication(OpenIdConnectDefaults.AuthenticationScheme)
        .AddMicrosoftWebApp(Configuration);
```

</td>
</tr>

<tr>
<td>

```CSharp
services.AddSignIn(Configuration);
services.AddWebAppCallsProtectedWebApi(Configuration)
        .AddInMemoryTokenCache();
```

</td>
<td>

```CSharp
services.AddMicrosoftWebAppAuthentication(Configuration)
        .AddMicrosoftWebAppCallsWebApi(Configuration,
               new string[] { Constants.ScopeUserRead })
        .AddInMemoryTokenCaches();
```

or

```CSharp
services.AddAuthentication(OpenIdConnectDefaults.AuthenticationScheme)
        .AddMicrosoftWebApp(Configuration)
        .AddMicrosoftWebAppCallsWebApi(Configuration, 
               new string[] { Constants.ScopeUserRead })
        .AddInMemoryTokenCaches();
```

</td>
</tr>

<tr>
<td>

```CSharp
services.AddProtectedWebApi(Configuration);
```

</td>
<td>

```CSharp
services.AddMicrosoftWebApiAuthentication(Configuration);
```

or

```CSharp
services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
        .AddMicrosoftWebApi(Configuration);
```

</td>
</tr>


<tr>
<td>

```CSharp
services.AddProtectedWebApi(Configuration)
        .AddProtectedApiCallsWebApis(Configuration)
        .AddInMemoryTokenCaches();
```

</td>
<td>

```CSharp
services.AddMicrosoftWebApiAuthentication(Configuration)
        .AddMicrosoftWebApiCallsWebApi(Configuration)
        .AddInMemoryTokenCaches();
```

or

```CSharp
services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
        .AddMicrosoftWebApi(Configuration)
        .AddMicrosoftWebApiCallsWebApi(Configuration)
        .AddInMemoryTokenCaches();
```

</td>
</tr>
</table>

The following APIs were renamed, but also their signature changed

<table>
<tr>
<td>0.1.x</td>
<td>0.2.x</td>
</tr>
<tr>
<td>

One of the `AddSignIn` method was taking delegates to initialize
`OpenIdConnectOptions` and `MicrosoftIdentityOptions`, however this
did not make a lot of sense since `MicrosoftIdentityOptions` inherits
from `OpenIdConnectOptions`.

```CSharp
service.AddSignIn(
options => { configureOpenIdConnectOptions(options)},
options => { configureMicrosoftIdentityOptions(options)});
```

</td>

<td>

Now, `AddMicrosoftWebApp` takes the delegates to initialize
`MicrosoftIdentityOptions`. It also has an optional delegate
to initialize `CookieAuthenticationOptions`.

```CSharp
service.AddAuthentication()
       .AddMicrosoftWebApp(options => {
        configureMicrosoftIdentityOptions(options)
       });
```

</td>
</tr>
</table>


- `ITokenAcquisition.ReplyForbiddenWithWwwAuthenticateHeader` was renamed to `ITokenAcquisition.ReplyForbiddenWithWwwAuthenticateHeaderAsync` as this is an async method. This method is used in Web APIs when they receive from Azure AD an `MsalUiRequiredException`, so that they can propagate the required information to their client (usually the client needs to prompt the user to re-sign-in or consent for more scopes)

  ```CSharp
  catch (MsalUiRequiredException ex)
  {
   await tokenAcquisition.ReplyForbiddenWithWwwAuthenticateHeaderAsync(scopes, ex);
   return string.Empty;
  }
  ```

- `MicrosoftIdentityOptions` does no longer have the following properties: `ForceHttpsRedirectUris`, `PostLogoutRedirectUri`, `RedirectUri`, `SingletonTokenAcquisition`. The first three properties were used in the case of deployment to Linux containers. The ASP.NET Core team made us aware that this was only solving the problem partially and that there was a dedicated way to solve this problem. We've updated the [Deploying Web apps to App services as Linux containers](Deploying-Web-apps-to-App-services-as-Linux-containers) article with all the details. The last property was used to have the `ITokenAcquisition` service as a singleton in the case calling Microsoft Graph with the Microsoft Graph SDK. This is no longer necessary as the templates were changed to request a singleton without requiring you to specify it. See [AddMicrosoftGraph](https://github.com/AzureAD/microsoft-identity-web/blob/2f133d17230bf753acbd7b70ceb5a0a3378adaba/ProjectTemplates/templates/RazorPagesWeb-CSharp/Services/MicrosoftGraphServiceExtensions.cs#L27)

- `MsalMemoryTokenCacheOptions.SlidingExpiration` was renamed to `MsalMemoryTokenCacheOptions.AbsoluteExpirationRelativeToNow` in order to align with the `MemoryTokenCache` options.

You'll probably not be affected by the following changes unless you tried to develop your own token cache serialization:

- `IMsalTokenCacheProvider.ClearAsync()` method now takes a `homeAccountId` parameter. Also the token cache for each account is now removed from the token cache serialization storage when there are no token in the cache. This will help you saving in costs for Azure storage, SQL database etc ...
- `MsalAbstractTokenCacheProvider`'s implementation has changed because MSAL.NET now proposes the name of the cache key for the token cache, which is the best adapted to each situation (sign-in and call an API, with the Authorization code flow, Web API calling a web API with the on behalf of flow, or application calling another application on its own behalf, with the on-behalf of flow.

## Improvements

### Role validation in Web APIs called by daemon

Web APIs can now validate application roles in controllers by calling `ValidateAppRole(this HttpContext context, params string[] acceptedRoles)`:

```CSharp

{
 HttpContext.ValidateAppRole(new string[] {"access_as_application" });
}
```

### Microsoft.Identity.Web now supports .NET 5.0

Microsoft.Identity.Web now supports .NET 5.0 in addition to .NET Core 3.1. The templates were also updated and generate multi-targeted project, but you can always choose a platform only by removing the target you don't want. See the [TargetFrameworks](https://github.com/AzureAD/microsoft-identity-web/blob/2f133d17230bf753acbd7b70ceb5a0a3378adaba/ProjectTemplates/templates/RazorPagesWeb-CSharp/Company.WebApplication1.csproj#L3)

### Web app and web APIs project templates now generate code to call downstream web APIs

The Web app and Web APIs project templates now support additional options to generate web apps and web api that call Microsoft Graph or another API:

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
