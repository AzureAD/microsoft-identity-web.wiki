## I configured an distributed (L2) cache but nothings gets written to it

This is most likely a configuration issue. When the L2 cache fails, Microsoft Identity Web will log an error, but proceed with the L1 cache. However, you might want to handle the error as soon as possible, so as to make sure persistence happens even if the app restarts. The error you'll see in the logs is similar to this one:

```Text
fail: Microsoft.Identity.Web.TokenCacheProviders.Distributed.MsalDistributedTokenCacheAdapter[0]
      [MsIdWeb] DistributedCache: Connection issue. InRetry? False Error message: It was not possible to connect to the redis server(s). UnableToConnect on localhost:5002/Interactive, Initializing/NotStarted, last: NONE, origin: BeginConnectAsync, outstanding: 0, last-read: 2s ago, last-write: 2s ago, keep-alive: 60s, state: Connecting, mgr: 10 of 10 available, last-heartbeat: never, global: 9s ago, v: 2.2.4.27433
```

However, because of the L1 cache support, the end user will have no disruption to their sign-in experience, being able to sign-in and call a downstream web API. The L2 cache, when back online, will be eventually consistent with the L1 cache.

As part of the `MsalDistributedTokenCacheAdapterOptions`, you can also take advantage of the `OnL2CacheFailure` property, which you'll add to the `Startup.cs` and can add custom code for handling the above error by examining the exception. You can tell the distributed cache adapter to retry (return `true`), or not (return `false`).

```csharp
services.Configure<MsalDistributedTokenCacheAdapterOptions>(options =>
{
    options.L1CacheOptions.SizeLimit = 10 * 1024 * 1024; // 10 Mb
    options.OnL2CacheFailure = (ex) =>
    {
        if (ex is StackExchange.Redis.RedisConnectionException)
        {
            // Attempt to act on the redis cache if at all possible?
            // Put here your reconnected code
            return true; // Retry
        } 
        return false;  // Don't retry.
    };
});
```


## I'm using encryption and I'm getting deserialization errors 

This is most likely a configuration problem related to encryption. Be aware that distributed systems do not share encryption keys by default! See 
[Key encryption at rest in Windows and Azure using ASP.NET Core](https://docs.microsoft.com/aspnet/core/security/data-protection/implementation/key-encryption-at-rest)

```csharp
// example key sharing 
services.AddDataProtection()
        .PersistKeysToAzureBlobStorage(new Uri("<blobUriWithSasToken>"))
        .ProtectKeysWithAzureKeyVault("<keyIdentifier>", "<clientId>", "<clientSecret>");
```

To investigate encryption issues on a distributed system, try the following:

```csharp
// 1. configure the data protection 

// 2. get the data protector
 IDataProtectionProvider? dataProtectionProvider = serviceProvider.GetService(typeof(IDataProtectionProvider)) as IDataProtectionProvider;
var protector = dataProtectionProvider?.CreateProtector(DefaultPurpose);

// 3. use protector to encrypt and decrypt data
protector.Protect(message); // on machine 1
protector.Unprotect(message); // on machine 2
```

## My memory cache (L1) grows too much and crashes my server

## My users get prompted for MFA often even after they completed MFA
