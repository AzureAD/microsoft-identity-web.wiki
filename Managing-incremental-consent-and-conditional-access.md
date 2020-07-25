## Incremental consent and conditional access: they require user interaction

### Incremental consent

The Microsoft identity platform allows you to let the user incrementally consent to an application to access more resources / web APIs on their behalf (that is to consent to more scopes) as they are needed. This is named incremental consent. This means that, in a Web app a controller action could require some scopes, and then another controller action could require more scopes, and this will trigger an interaction with the user of the web application so that they consent for these new scopes. 

### Conditional access

It can also happen that, when requesting a token to call a (downstream) web API, your web app or web API receives a claims challenge exception instructing the app that the user needs to provide more claims (for instance the user needs to perform multi factor authentication). This happens for some specific web APIs for which the tenant administrator had added conditional access policies. From your point of view, as an application developer, this looks the same as incremental consent: the user needs will get through a consent screen, which will trigger more user flows, such as performing multi-factor authentication.

### How to handle them: this depends on your type of app / technology

The way for your app to handle conditional access and incremental consent is different depending on if you are building:
- a Web app (where interaction is possible with the user), 
- or a web API (where interaction is not possible, and therefore where the information needs to be propagated back to the client). 

For web apps, it's also different depending if you implement an ASP.NET Core MVC controller, a Blazor page, or a Razor page.


## Handling incremental consent or conditional access in web apps

### In MVC controllers

In MVC controllers, you'll need to use the [AuthorizeForScopes] attribute on each controller action.

### In Razor pages

In MVC controllers, you'll need to use the [AuthorizeForScopes] attribute on the class representing the Razor page.

### In Blazor

In Blazor, you'll need to inject a service, and catch the exceptions so that the user is re-signed-in and consents / performs conditional access

## Handling incremental consent or conditional access in web APIs

In a Web API, your controller action will need to explicity call ITokenAcquisition.WwwAuthenticate