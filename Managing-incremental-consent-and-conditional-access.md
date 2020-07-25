# Incremental consent 

The Microsoft identity platform allows you to let the user incrementally consent to an application to access more resources / web APIs on their behalf (that is to consent to more scopes) as they are needed. This is named incremental consent. This means that, in a Web app a controller action could require some scopes, and then another controller action could require more scopes, and this will trigger an interaction with the user of the web application so that they consent for these new scopes. The way to do it is different depending on if you are building a Web app (where interaction is possible with the user), or a web API (where interaction is not possible, and therefore where the information needs to be propagated back to the client. For web apps, it's also different depending if you have an ASP.NET Core MVC controller, a Blazor page, or a Razor page.

# conditional access

