# Azure AD B2C limitations

Microsoft.Identity.Web makes the experience of developing web apps and web APIs for Azure AD and Azure AD B2C very similar. There are, however, limitations of the Azure AD B2C service which Microsoft.Identity.Web cannot work around:

## Azure AD B2C protected web APIs cannot call downstream APIs

Azure AD B2C does not support the [On behalf of flow](https://docs.microsoft.com/azure/active-directory/develop/v2-oauth2-on-behalf-of-flow) used in [web APIs calling downwstream APIs](https://docs.microsoft.com/azure/active-directory/develop/scenario-web-api-call-api-overview). This means that Azure AD B2C Web Apis won't be able to call downstream web apis. The project webapi project template in .NET Core 5 (or webapi2 in Microsoft.Identity.Web.ProjectTemplates) is aware of this limitation and does not propose code that would call a downstream API. 

## Azure AD B2C web apps need to re-sign-in the user if they call several web APIS

Azure AD B2C web apps cannot call several web APIs without the users re-signing-in. 


## You cannot use GetTokenForAppAsync in Azure AD B2C web apps.

Azure AD B2C does not support the [Client credentials flow]() used in [daemon scenarios](). Therefore you won't be able to use GetTokenForAppAsync in B2C web apps.
