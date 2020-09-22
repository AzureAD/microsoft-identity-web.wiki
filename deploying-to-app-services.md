When you deploy your web app or web API to Azure web services, make sure that you **turn off** the App Services authentication even if the message in app services tells you that anonymous access is enabled. Indeed it is enabled at that level, but your web app or web API is protected by Microsoft.identity.Web

![image](https://user-images.githubusercontent.com/13203188/89042701-a6097d80-d347-11ea-88e7-b2c12ec767c8.png)

If you turned on App Services authentication, this won't work (you'll get a 401).

We have a GitHub issue to ensure that Microsoft.Identity.Web understands the tokens issued by App Services when its authentication is turned on (See [[Feature Request] Detect and support Easy Auth enhancement scenario: azure](https://github.com/AzureAD/microsoft-identity-web/issues/8)).
