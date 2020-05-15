Web apps and Web APIs are confidential client applications.

They can prove their identity to Azure AD by 3 means:
- client secrets
- client certificates
- client assertions

Today, Microsoft.Identity.Web enables developers to provide client secrets.
In addition to Client secret, we'd want Microsoft.Identity.Web to support client certificates. The constraints are the following:
- enable several ways of getting the certificate. You'd provide a description on how to get the certificate.
  - from the certificate store (Windows) and a thumbprint ("440A5BE6C4BE2FF02A0ADBED1AAA43D6CF12E269")
  - from the certificate store (Windows) and a distinguished name ("CN=TestCert")
  - from a path on the disk (probably only for debugging locally)
  - directly from a base64 representation of the certificate
  - from a KeyVault address.
- getting the certificate just in time, rather than paying the startup cost. For instance for a web app that signs in a user, not load the certificate until an access token is needed to call a Web API.
- when the certificate is stored in KeyVault, leverage Managed identity (probably though the Azure SDK for .NET)
- help you rotating your certificates but letting you provide several (2) certificates

It's a different topic, but still touching on certificates: Web APIs can request token encryption (for privacy reasons). This is even compulsory for 1P Web APIs that access MSA identities. We also want to let you pass decryption certificates with the same flexibility as 

The current proposal is to have the following options to specify both client certificates and decrypt certificates from the configuration file.

```Json
{
  "AzureAd": {
    "Instance": "https://login.microsoftonline.com/",
    "Domain": "msidentitysamplestesting.onmicrosoft.com",
    "TenantId": "7f58f645-c190-4ce5-9de4-e2b7acd2a6ab",
    "ClientId": "86699d80-dd21-476a-bcd1-7c1a3d471f75",
    "CallbackPath": "/signin-oidc",
    "SignedOutCallbackPath ": "/signout-callback-oidc",

    // To call an API
    "ClientSecret": "[Copy the client secret added to the app from the Azure portal]",

    // Exclusive with "ClientSecret"
    "ClientCertificates": [
      {
        "CertificateFromThumbprint": {
          "StoreLocation": "CurrentUser", // Optional, default = CurrentUser
          "StoreName": "My",              // Optional, default = My
          "certificateThumbprint": "440A5BE6C4BE2FF02A0ADBED1AAA43D6CF12E269"
        }
      },
      {
        "CertificateFromSubjectDistinguishedName": {
          "StoreLocation": "CurrentUser", // Optional, default = CurrentUser
          "StoreName": "My",              // Optional, default = My
          "certificateSubjectDistinguishedName": "CN=TestCert"
        }
      },
      {
        "CertificateFromPath": "C:\Users\myname\Documents\TestJWE.pfx",
        "CertificatePassword": "TestJWE"
      },
      {
        "CertificateFromBase64Encoded": "Base64Encoded"
      },
      {
        "CertificateFromKeyVault": "https://vaultname.vault.azure.net/certificates/certificateid/3fb1c62f74b844b0a2d9f1a3d289648d"
      }
    ],
    "TokenDecryptionCertificates": [
      {
        // Same possibilities as for the client certificates
      }
    ],

    "SingletonTokenAcquisition" :  true

  },
  "TodoList": {
    /*
      TodoListScope is the scope of the Web API you want to call. This can be: "api://a4c2469b-cf84-4145-8f5f-cb7bacf814bc/access_as_user",
      - a scope for a V2 application (for instance api://b3682cc7-8b30-4bd2-aaba-080c6bf0fd31/access_as_user)
      - a scope corresponding to a V1 application (for instance <GUID>/user_impersonation, where  <GUID> is the
        clientId of a V1 application, created in the https://portal.azure.com portal.
    */
    "TodoListScope": "api://a4c2469b-cf84-4145-8f5f-cb7bacf814bc/access_as_user",
    "TodoListBaseAddress": "https://localhost:44351"

  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "AllowedHosts": "*"
}

```


## Sample code to load certificates

```Csharp

    public static class CertificatesExtension
    {
        /// <summary>
        /// Adds a certificate from its thumbprint (Windows Only)
        /// </summary>
        /// <param name="builder">Confidential client application builder</param>
        /// <param name="certificateThumbprint">Thumbprint of the certificate</param>
        /// <param name="certificateStoreLocation">[Optional], on Windows, specifies the store location. By default this is <c>CurrentUser</c></param>
        /// <param name="certificateStoreName">[Optional], on Windows, specifies the store name. By default this is <c>My</c></param>
        /// <returns>The builder to chain parameters</returns>
        public static ConfidentialClientApplicationBuilder
            WithLocalCertificateFromThumbprint(this ConfidentialClientApplicationBuilder builder,
                                      string certificateThumbprint,
                                      StoreLocation certificateStoreLocation = StoreLocation.CurrentUser,
                                      StoreName certificateStoreName = StoreName.My)
        {
            X509Store x509Store = new X509Store(certificateStoreName, certificateStoreLocation);
            X509Certificate2 cert = FindCertificateByCriterium(x509Store, X509FindType.FindByThumbprint, certificateThumbprint);
            return builder.WithCertificate(cert);
        }

        /// <summary>
        /// Adds a certificate from its subject distinguished name (Windows Only)
        /// </summary>
        /// <param name="builder">Confidential client application builder</param>
        /// <param name="certificateSubjectDistinguishedName">Subject distinguished name of the certificate (for instance "CN=my cert")</param>
        /// <param name="certificateStoreLocation">[Optional], on Windows, specifies the store location. By default this is <c>CurrentUser</c></param>
        /// <param name="certificateStoreName">[Optional], on Windows, specifies the store name. By default this is <c>My</c></param>
        /// <returns>The builder to chain parameters</returns>
        public static ConfidentialClientApplicationBuilder
            WithLocalCertificateFromDistinguishedName(this ConfidentialClientApplicationBuilder builder,
                                            string certificateSubjectDistinguishedName,
                                            StoreLocation certificateStoreLocation = StoreLocation.CurrentUser,
                                            StoreName certificateStoreName = StoreName.My)
        {
            X509Store x509Store = new X509Store(certificateStoreName, certificateStoreLocation);
            var by = X509FindType.FindBySubjectDistinguishedName;
            X509Certificate2 cert = FindCertificateByCriterium(x509Store, X509FindType.FindBySubjectDistinguishedName, certificateSubjectDistinguishedName);
            return builder.WithCertificate(cert);
        }

        /// <summary>
        /// Adds a certificate from its based 64 encoded representation
        /// </summary>
        /// <param name="builder">Confidential client application builder</param>
        /// <param name="certificateBase64">Base 64 representation of the certificate</param>
        /// <returns>The builder to chain parameters</returns>
        public static ConfidentialClientApplicationBuilder WithCertificate(this ConfidentialClientApplicationBuilder builder,
    string certificateBase64)
        {
            byte[] decoded = Convert.FromBase64String(certificateBase64);
            X509Certificate2 cert = new X509Certificate2(decoded);
            return builder.WithCertificate(cert);
        }

        /// <summary>
        /// Adds a certificate from its based 64 encoded representation
        /// </summary>
        /// <param name="builder">Confidential client application builder</param>
        /// <param name="certificateFileName">Path of the certificate</param>
        /// <param name="password">[Optional] password for the certificate</param>
        /// <returns>The builder to chain parameters</returns>
        public static ConfidentialClientApplicationBuilder WithCertificateFromPath(this ConfidentialClientApplicationBuilder builder,
string certificateFileName, string password=null)
        {
            X509Certificate2 cert = new X509Certificate2(certificateFileName, password, X509KeyStorageFlags.EphemeralKeySet);
            return builder.WithCertificate(cert);
        }


        /// <summary>
        /// Find a certificate by criteria
        /// </summary>
        /// <param name="x509Store"></param>
        /// <param name="identifierCriterium"></param>
        /// <param name="certificateIdentifier"></param>
        /// <returns></returns>
        private static X509Certificate2 FindCertificateByCriterium(X509Store x509Store, X509FindType identifierCriterium, string certificateIdentifier)
        {
            x509Store.Open(OpenFlags.ReadOnly);

            X509Certificate2Collection certCollection = x509Store.Certificates;

            // Find unexpired certificates.
            X509Certificate2Collection currentCerts = certCollection.Find(X509FindType.FindByTimeValid, DateTime.Now, false);

            // From the collection of unexpired certificates, find the ones with the correct name.
            X509Certificate2Collection signingCert = currentCerts.Find(identifierCriterium, certificateIdentifier, false);

            // Return the first certificate in the collection, has the right name and is current.
            var cert = signingCert.OfType<X509Certificate2>().OrderByDescending(c => c.NotBefore).FirstOrDefault();
            return cert;
        }


public class ConfidentialClientApplicationOptions: ApplicationOptions
{
    /// <summary>
    ///  Client secret for the confidential client application.
    ///  This secret (application password) is provided by the application registration portal, 
    ///  or provided to Azure AD during the application registration with 
    ///  PowerShell AzureAD, PowerShell AzureRM, or Azure CLI.
    /// </summary>
    public string ClientSecret {get;set;}

    /// <summary>
    /// Base64 encoded string containing the certificate (with private key)
    /// </summary>
    public string Base64EncodedCertificateString { get; set; }

    /// <summary>
    /// Distinguised name of the certificate in the local certificate store. The
    /// store location is settable by <see cref="LocalCertificateStoreLocation"/>
    /// (if not set it's default value is <see cref="StoreLocation.CurrentUser"/>
    /// and the store name is settable by <see cref="LocalCertificateStoreName"/>
    /// which default value is <see cref="StoreName.My"/>. Learn more from https://aka.ms/msal-net-certificates
    /// </summary>
    /// <remarks>This property is mutually exclusive with <see cref="LocalCertificateThumbprint"/>,
    /// <see cref="CertificatePath"/> or <see cref="Base64EncodedCertificateString"/>. If you provide
    /// several of them, a meaningful exception will be thrown
    /// </remarks>
    public string LocalCertificateFromDistinguishedName { get; set; }

    /// <summary>
    /// On Windows machines, certificate store location used to designate a certificate
    /// by distinguised name (<see cref="LocalCertificateFromDistinguishedName"/>) or
    /// thumbprint (<see cref="LocalCertificateThumbprint"/>). 
    /// The default value is <see cref="StoreLocation.CurrentUser"/>
    /// Learn more from https://aka.ms/msal-net-certificates
    /// </summary>
    public StoreLocation LocalCertificateStoreLocation { get; set; } = StoreLocation.CurrentUser;

    /// <summary>
    /// On Windows machines, certificate store name used to designate a certificate
    /// by distinguised name (<see cref="LocalCertificateFromDistinguishedName"/>) or
    /// thumbprint (<see cref="LocalCertificateThumbprint"/>). 
    /// The default value is <see cref="StoreName.My"/>
    /// Learn more from https://aka.ms/msal-net-certificates
    /// </summary>
    public StoreName LocalCertificateStoreName { get; set; } = StoreName.My;

    /// <summary>
    /// thumbprint of the certificate in the local certificate store. The
    /// store location is settable by <see cref="LocalCertificateStoreLocation"/>
    /// (if not set it's default value is <see cref="StoreLocation.CurrentUser"/>
    /// and the store name is settable by <see cref="LocalCertificateStoreName"/>
    /// which default value is <see cref="StoreName.My"/>. Learn more from https://aka.ms/msal-net-certificates
    /// </summary>
    /// <remarks>This property is mutually exclusive with <see cref="LocalCertificateFromDistinguishedName"/>,
    /// <see cref="CertificatePath"/> or <see cref="Base64EncodedCertificateString"/>. If you provide
    /// several of them, a meaningful exception will be thrown
    /// </remarks>
    public string LocalCertificateThumbprint { get; set; }

    /// <summary>
    /// Path from which to retrieve a certificate. Most certificate
    /// have a password that can be expressed using <see cref="CertificatePassword"/>
    /// </summary>
    public string CertificatePath { get; set; }

    /// <summary>
    /// Password of a certificate retrieved by path with the
    /// <see cref="CertificatePath"/> property
    /// </summary>
    public string CertificatePassword { get; set; }
}
    }
```