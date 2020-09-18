In some scenarios, you want the same ASP.NET Core app to be both a web app and a web API. This requires supporting multiple authentication schemes. When using Microsoft Identity Web, this can be setup like so:

services.AddAuthentication(OpenIDConnectDefaults.AuthenticationScheme)
        .AddMicrosoftIdentityWebApp(Configuration, "AzureAd")
            .EnableTokenAcquisitionToCallDownstreamApi()
            .AddInMemoryTokenCaches();

services.AddAuthentication()
        .AddMicrosoftIdentityWebApi(Configuration, "AzureAdApi", JwtBearerDefaults.AuthenticationScheme)
            .EnableTokenAcquisitionToCallDownstreamApi();

