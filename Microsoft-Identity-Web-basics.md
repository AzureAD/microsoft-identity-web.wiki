# Why use Microsoft.Identity.Web?

Microsoft Identity Web provides the glue between ASP.NET Core middleware and MSAL to bring a clearer, more robust developer experience, which also leverages the power of the Microsoft identity platform (formerly Azure AD v2.0 endpoint), and leverages OpenId Connect middleware, which means developers can develop applications which allow several identity providers, including integration with B2C.

Microsoft Identity Web also leverages [Microsoft Authentication Library (MSAL)](https://github.com/azuread/microsoft-authentication-library-for-dotnet), which will fetch the tokens and provides token cache extensibility.

Today, without Microsoft Identity Web, when doing

   `dotnet new --auth`

and creating a Web App from an ASP.NET core template, the application is targeting the Azure AD v1.0 endpoint, which means sign-in with a work or school account is the only option for customers. There is also no issuer validation happening in multi-tenant applications. The Web Apps and Web APIs that are created do not call downstream Web APIs, if a developer wanted to call a downstream Web API, they would need to leverage MSAL.

## Microsoft.Identity.Web provides project templates

Microsoft.Identity.Web project templates bring many features that were not available in ASP.NET Core 3.1 project templates

![image](https://user-images.githubusercontent.com/13203188/93343934-5a486000-f831-11ea-9a09-a6a231d198f7.png)

Here are the available project templates 

![image](https://user-images.githubusercontent.com/13203188/93343955-603e4100-f831-11ea-9cd8-7025f6361453.png)