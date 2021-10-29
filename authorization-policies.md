
## Required scopes

You have several ways of specifying that scopes are required to call a web API:
- using the `RequiredScopes` on a controller, or a controller action
- defining authentication policies at the level of your application, and enforcing them for the app, or on any `[Authorize]` attribute (using the Policy= property of that attribute)

### Required scopes attribute

The `RequiredScopes` have two exclusive parameters:
- scopes
- configuration entry pointing to scopes

```csharp
[RequiredScopes("access_as_user")}
public class Controller : ApiController
{
}
```

### Authentication policies

```csharp
  policy="MyPolicy";
  services.AddAuthorization(options =>
  {
   options.AddPolicy(policy, policyBuilder => {
     policyBuilder.Requirements.Add(new ScopeAuthorizationRequirement() { RequiredScopesConfigurationKey = $"{ConfigSectionName}:Scope" });
    });
  });
```

```csharp
  policy="MyPolicy";
  services.AddAuthorization(options =>
  {
   options.AddPolicy(policy, policyBuilder => {
     policyBuilder.RequireScope(scopes?.Split(' '));
    });
  });
```

and then on the controller or controller action:

```csharp
[Authorize(Policy="MyPolicy")}
public class Controller : ApiController
{
}
```