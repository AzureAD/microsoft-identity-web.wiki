Currently, ASP.NET Core web app templates (`dot net new mvc -auth`) create web apps that sign in users with the Azure AD v1.0 endpoint, allowing users to sign in with their organizational accounts (also called *Work or school accounts*).

This library adds `ServiceCollection` extension methods for use in the ASP.NET Core web app **Startup.cs** file. These extension methods enable the web app to sign in users with the Microsoft identity platform and, optionally, enable the web app to call APIs on behalf of the signed-in user.

### Web apps that sign in users - Startup.cs

#### With Azure AD

Assuming you have a similar configuration in `appsettings.json` to enable the web app:
```
{
  "AzureAd": {
    "Instance": "https://login.microsoftonline.com/",
    "Domain": "msidentitysamplestesting.onmicrosoft.com",
    "TenantId": "7f58f645-c190-4ce5-9de4-e2b7acd2a6ab",
    "ClientId": "86699d80-dd21-476a-bcd1-7c1a3d471f75",
    "CallbackPath": "/signin-oidc",
    "SignedOutCallbackPath ": "/signout-callback-oidc",

    // To call an API
    "ClientSecret": "[Copy the client secret added to the app from the Azure portal]"
  },
...
}
```

To enable users to sign in with the Microsoft identity platform, replace this code in your web application's *Startup.cs* file:

```CSharp
using Microsoft.Identity.Web;

public class Startup
{
  ...
  public void ConfigureServices(IServiceCollection services)
  {
   ...
   services.AddAuthentication(AzureADDefaults.AuthenticationScheme)
           .AddAzureAD(options => Configuration.Bind("AzureAd", options));
   ...
  }
  ...
}
```

...to use the `AuthenticationBuilder`, with this code:

```CSharp
using Microsoft.Identity.Web;

public class Startup
{
  ...
  public void ConfigureServices(IServiceCollection services)
  {
   ...
      services.AddAuthentication(OpenIdConnectDefaults.AuthenticationScheme)
              .AddSignIn(Configuration);
   ...
  }
  ...
}
```

or, if you want to use the services directly, use this code:

```CSharp
using Microsoft.Identity.Web;

public class Startup
{
  ...
  public void ConfigureServices(IServiceCollection services)
  {
   ...
      services.AddSignIn(Configuration);
   ...
  }
  ...
}
```

This method adds authentication with the Microsoft identity platform. This includes validating the token in all scenarios (single- and multi-tenant applications) in the Azure public and national clouds.

See also:

- [ASP.NET Core Web app incremental tutorial](https://github.com/Azure-Samples/active-directory-aspnetcore-webapp-openidconnect-v2/tree/master/1-WebApp-OIDC/1-1-MyOrg) chapter 1.1, *Sign in users in your organization*
- [Web App that signs-in users](https://docs.microsoft.com/azure/active-directory/develop/scenario-web-app-sign-user-overview) scenario overview in the Microsoft identity platform documentation, and related articles

#### With Azure AD B2C

The principle is the same, except that the appsettings.json has generally a section named "AzureAdB2C" (but you can choose the name you want, provided it's consistent with what you use in the `AddSignIn` method, and you need to declare policies.

```json
{
  "AzureAdB2C": {
    "Instance": "https://fabrikamb2c.b2clogin.com",
    "ClientId": "fdb91ff5-5ce6-41f3-bdbd-8267c817015d",
    "Domain": "fabrikamb2c.onmicrosoft.com",
    "SignedOutCallbackPath": "/signout/B2C_1_susi",
    "SignUpSignInPolicyId": "b2c_1_susi",
    "ResetPasswordPolicyId": "b2c_1_reset",
    "EditProfilePolicyId": "b2c_1_edit_profile", // Optional profile editing policy
```

The startup.cs file is then:

```CSharp
using Microsoft.Identity.Web;

public class Startup
{
  ...
  public void ConfigureServices(IServiceCollection services)
  {
   ...
      AddSignIn(Configuration, "AzureAdB2C");
   ...
  }
  ...
}
```

See also:

- [ASP.NET Core Web app incremental tutorial](https://github.com/Azure-Samples/active-directory-aspnetcore-webapp-openidconnect-v2/tree/master/1-WebApp-OIDC/1-5-B2C) chapter 1.5, *Sign in users with Azure AD B2C*



### Web apps that sign in users and call web APIs on behalf of the signed-in user - Startup.cs

If you want your web app to call web APIs, add the `.AddWebAppCallsProtectedWebApi()` line, and then choose a token cache implementation, for example `.AddInMemoryTokenCaches()`:

![WebAppBuilderExtensionsMethods](https://user-images.githubusercontent.com/19942418/78593320-4b2da280-77fb-11ea-9c65-7a7714cc6514.png)

![WebAppServiceExtensionsMethods](https://user-images.githubusercontent.com/19942418/78593166-0b66bb00-77fb-11ea-8e97-411651142627.png)

```CSharp
using Microsoft.Identity.Web;

public class Startup
{
 const string scopesToRequest = "user.read";
  ...
  public void ConfigureServices(IServiceCollection services)
  {
   ...
   services.AddSignIn(Configuration)
           .AddWebAppCallsProtectedWebApi(Configuration,
                                          new string[] { scopesToRequest })
           .AddInMemoryTokenCaches();
   ...
  }
  ...
}
```

By default, `AddSignIn` gets the configuration from the "AzureAD" section of the configuration files. It has
several parameters you can change.

The proposed token cache serialization is in memory. You can also use the session cache, or various distributed caches.

#### Optimization

Note that you, from version 0.1.3-preview, you no longer need to pass-in the scopes to request when calling `AddWebAppCallsProtectedWebApi`. You can do that just in time in the controller (see [Web app controller](#web-app-controller) below)


```CSharp
using Microsoft.Identity.Web;

public class Startup
{
  ...
  public void ConfigureServices(IServiceCollection services)
  {
   ...
   services.AddSignIn(Configuration)
           .AddWebAppCallsProtectedWebApi(Configuration)
           .AddInMemoryTokenCaches();
   ...
  }
  ...
}
```

### Web app controller

For your web app to call web APIs on behalf of the signed-in user, add a parameter of type `ITokenAcquisition` to the constructor of your controller (the `ITokenAcquisition` service will be injected by dependency injection by ASP.NET Core).

![ITokenAcquisition](https://user-images.githubusercontent.com/19942418/78518063-162a3d00-7774-11ea-9866-9bf94f4435de.png)

```CSharp
using Microsoft.Identity.Web;

[Authorize]
public class HomeController : Controller
{
  readonly ITokenAcquisition tokenAcquisition;

  public HomeController(ITokenAcquisition tokenAcquisition)
  {
   this.tokenAcquisition = tokenAcquisition;
  }
  ...
```

Then, in your controller actions, call `ITokenAcquisition.GetAccessTokenForUserAsync`, passing the scopes for which to request a token. The other methods of ITokenAcquisition are used from the `AddWebAppCallsProtectedWebApi()` method and similar methods for web APIs (see below).

```CSharp
[Authorize]
public class HomeController : Controller
{
  readonly ITokenAcquisition tokenAcquisition;
  ...
  [AuthorizeForScopes(Scopes = new[] { "user.read" })]
  public async Task<IActionResult> Action()
  {
   string[] scopes = new []{"user.read"};
   string token = await tokenAcquisition.GetAccessTokenForUserAsync(scopes);
   ...
   // call the downstream API with the bearer token in the Authorize header
  }
```

The controller action is decorated with the `AuthorizeForScopesAttribute` which enables it to process the `MsalUiRequiredException` that could be thrown by the service implementing `ITokenAcquisition.GetAccessTokenForUserAsync`. The web app can then interact with the user and ask them to consent to the scopes, or re-sign in if needed.

![AuthorizeForScopes](https://user-images.githubusercontent.com/19942418/78518130-6d301200-7774-11ea-93a5-0184e097c2cf.png)

If your application wants to call a web API on behalf of itself (not of behalf of a user), you can use `ITokenAcquisition.GetAccessTokenForAppAsync`:

```CSharp
[Authorize]
public class HomeController : Controller
{
  readonly ITokenAcquisition tokenAcquisition;
  ...
  public async Task<IActionResult> Action()
  {
   string[] scopes = new []{"users.read.all"};
   string token = await tokenAcquisition.GetAccessTokenForAppAsync(scopes);
   ...
   // call the downstream API with the bearer token in the Authorize header
  }
```