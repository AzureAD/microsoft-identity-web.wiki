# Deploying Web apps to App services as Linux containers

Normally Microsoft.Identity.Web computes the redirect URI automatically depending on the deployed URL

However, when you deploy Web apps to App services as Linux containers, your application will be called by App Services on an http address, whereas its registered redirect URI in the app registration will be https.

This means that when a user browse to the web app, and you will be redirected to login.microsoftonline.com as expected, but with redirect_uri=`http://<your app service name>.azurewebsites.net/signin-oidc` instead of redirect_uri=`https://<your app service name>.azurewebsites.net/signin-oidc`

In order to get the right result, you will need to set two properties in the appsettings.json to the redirect URI which was registered for your app (the https:// redirect URI):

- "redirectUri" : "https://<your app service name>.azurewebsites.net/signin-oidc" 
- "PostLogoutRedirectUri" : "https://<your app service name>.azurewebsites.net/signout-oidc"

