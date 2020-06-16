[Microsoft Identity Web](https://www.nuget.org/packages/Microsoft.Identity.Web) is a library which contains a set of reusable classes used in conjunction with ASP.NET Core for integrating with the [Microsoft identity platform](https://docs.microsoft.com/en-us/azure/active-directory/develop/) (formerly *Azure AD v2.0 endpoint*) and [AAD B2C](https://docs.microsoft.com/en-us/azure/active-directory-b2c/).

This library is for specific usage with:

- [Web applications](web-apps), which sign in users and, optionally, call web APIs
- [Protected web APIs](web-apis), which optionally call protected downstream web APIs


 [Conceptual documentation](#conceptual-documentation)
  - [Getting started with Microsoft Identity Web](#getting-started-with-microsoft-identity-web)
    - [Details on signing-in users with a Web App](web-apps)
    - [Details on calling protected Web APIs](web-apis)
    - [Details on token cache serialization](token-cache-serialization)
    - [Create a ASP .NET Core Web API template with Microsoft Identity Web](#asp-net-core-web-api-template)
- [Roadmap](#roadmap)
- [Samples](#samples)

## Conceptual documentation

### Getting started with Microsoft Identity Web

Microsoft Identity Web provides the glue between ASP.NET Core middleware and MSAL to bring a clearer, more robust developer experience, which also leverages the power of the Microsoft identity platform (formerly Azure AD v2.0 endpoint), and leverages OpenId Connect middleware, which means developers can develop applications which allow several identity providers, including integration with B2C.

Microsoft Identity Web also leverages [Microsoft Authentication Library (MSAL)](https://github.com/azuread/microsoft-authentication-library-for-dotnet), which will fetch the tokens and provides token cache extensibility.

Today, without Microsoft Identity Web, when doing

   `dotnet new --auth`

and creating a Web App from an ASP.NET core template, the application is targeting the Azure AD v1.0 endpoint, which means sign-in with a work or school account is the only option for customers. There is also no issuer validation happening when the token is returned. The Web Apps and Web APIs that are created do not call downstream Web APIs, if a developer wanted to call a downstream Web API, they would need to leverage MSAL.

### ASP .NET Core Web app and Web API project templates

You can create new web apps and web APIs using the Microsoft identity platform (formerly Azure AD v2.0) or Azure AD B2C, and leveraging Microsoft.Identity.Web. For this, use the following `dotnet new` commands.

Audience: users to sign-in:
- AAD = Work or School accounts
- MSA = Personal Microsoft accounts
- B2C = Social accounts or local accounts (Azure AD B2C)

| Application   | Audience                                     | Dotnet new command                     |
|---------------|----------------------------------------------|----------------------------------------|
| Web API       | AAD - single tenant      | `dotnet new webapi2 --auth SingleAuth`    |
| Web API       | B2C             | `dotnet new webapi2 --auth IndividualB2C` |
| Razor Web app | AAD - single tenant      | `dotnet new webapp2 --auth SingleOrg`     |
| Razor Web app | AAD + MSA | `dotnet new webapp2 --auth MultiOrg`      |
| Razor Web app | B2C              | `dotnet new webapp2 --auth IndividualB2C` |
| MVC Web app | AAD - single tenant      | `dotnet new mvc2 --auth SingleOrg`     |
| MVC Web app | AAD + MSA | `dotnet new mvc2 --auth MultiOrg`      |
| MVC Web app | B2C             | `dotnet new mvc2 --auth IndividualB2C` |

For details see [Web app templates](web-app-template) and [Web API templates](web-api-template).

## Roadmap

Date | Release | Blog post| Main features
------| ------- | ---------| ---------
*(Not Started)* | *Microsoft Identity Web vFuture* | |
*(Next/In progress)* | [See milestones](https://github.com/AzureAD/microsoft-identity-web/milestones) | |
*Releases* | [All releases](https://github.com/AzureAD/microsoft-identity-web/releases) |   |
June 16th, 2020 | [0.1.5-preview](https://github.com/AzureAD/microsoft-identity-web/milestone/6) | **0.1.5-preview** | Support for client and token decryption certificates, use `System.Text.Json` instead of `Newtonsoft.Json`, add `ForceHttpsRedirectUris` option. See [release notes](https://github.com/AzureAD/microsoft-identity-web/releases/tag/0.1.5-preview) for details.
June 1st, 2020 | [0.1.4-preview](https://github.com/AzureAD/microsoft-identity-web/milestone/7) | **0.1.4-preview** | Support token acquisition service as a singleton, fix redirect with an unauthorized account, use `user_info` for guest accounts. See [release notes](https://github.com/AzureAD/microsoft-identity-web/releases/tag/0.1.4-preview) for details.
May 15th, 2020 | [0.1.3-preview](https://github.com/AzureAD/microsoft-identity-web/milestone/5) | **0.1.3-preview** | Sign-in without passing in scopes is supported, specify the redirectUri and postLogoutRedirectUri, bug fixes. See [release notes](https://github.com/AzureAD/microsoft-identity-web/releases/tag/0.1.3-preview) for details.
May 7th, 2020 | [0.1.2-preview](https://github.com/AzureAD/microsoft-identity-web/milestone/3?closed=1) | **0.1.2-preview** | Performance improvements (HttpClientFactory, issuer cache, better error message when the client secret is missing) and bug fixes. See [release notes](https://github.com/AzureAD/microsoft-identity-web/releases/tag/0.1.2-preview) for details.
April 22th, 2020 | [0.1.1-preview](https://github.com/AzureAD/microsoft-identity-web/releases/tag/0.1.1-preview) | **0.1.1-preview** | Surface `ClaimsConstants` class and bug fixes. See [release notes](https://github.com/AzureAD/microsoft-identity-web/releases/tag/0.1.1-preview) for details.
April 13th, 2020 | [0.1.0-preview](https://github.com/AzureAD/microsoft-identity-web/releases/tag/0.1.0-preview) | [Documentation](https://github.com/AzureAD/microsoft-identity-web/wiki) | First preview NuGet package.

For previous, or intermediate releases, see [releases](https://github.com/AzureAD/microsoft-identity-web/releases). See also [Semantic versioning - API change management](Semantic-versioning-and-API-management) to understand changes in Microsoft Identity Web public API, and [Microsoft Identity Web Release Cadence](Release-Cadence) to understand when Microsoft Identity Web is released.

## Samples

### Web App Samples

To see Microsoft Identity Web in action, or learn how to sign-in users with a Web App and call a protected Web Api, use this incremental tutorial on ASP .NET Core Web Apps which signs-in users (including in your org, many orgs, orgs + personal accounts, sovereign clouds) and calls Web APIs (including Microsoft Graph), while leveraging Microsoft Identity Web. [See the incremental tutorial.](https://github.com/Azure-Samples/active-directory-aspnetcore-webapp-openidconnect-v2)

- [Web App which signs in users](https://github.com/Azure-Samples/active-directory-aspnetcore-webapp-openidconnect-v2/tree/master/1-WebApp-OIDC)
- [Web App which signs in users and calls Graph](https://github.com/Azure-Samples/active-directory-aspnetcore-webapp-openidconnect-v2/tree/master/2-WebApp-graph-user)
- [Web App which signs in users and calls multiple Web APIs](https://github.com/Azure-Samples/active-directory-aspnetcore-webapp-openidconnect-v2/tree/master/3-WebApp-multi-APIs)
- See the [incremental tutorial](https://github.com/Azure-Samples/active-directory-aspnetcore-webapp-openidconnect-v2) for even more samples, including B2C.

### Web API Samples

To secure Web APIs and call downstream Web APIs, use this [ASP .NET Core incremental tutorial](https://github.com/Azure-Samples/active-directory-dotnet-native-aspnetcore-v2).

- [Protected Web API](https://github.com/Azure-Samples/active-directory-dotnet-native-aspnetcore-v2/tree/master/1.%20Desktop%20app%20calls%20Web%20API)
- [Web API calling downstream Web API](https://github.com/Azure-Samples/active-directory-dotnet-native-aspnetcore-v2/tree/master/2.%20Web%20API%20now%20calls%20Microsoft%20Graph)
- [Web API called by a Daemon Application](https://github.com/Azure-Samples/active-directory-dotnetcore-daemon-v2/tree/master/2-Call-OwnApi)
