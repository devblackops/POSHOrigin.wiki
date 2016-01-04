##What is a Secret?

Secrets are any sensitive data such as usernames and passwords that your resources require in order to test their state. The admin credential needed to connect to vSphere, the local administrator credential for the guest OS of a VM, or an Active Directory credential with rights to manage DNS records are all examples of secrets that will be needed in your configuration. You list secrets needed by your infrastructure resource alongside the rest of the configuration. The options you specify in your resource configuration dictate the required secrets you must list. How these secrets are resolved is specified in the [[resolver|Using Resolvers]] property of the secret. Each resource will have one or more **named** secrets that it will require. You must name the secrets in your configuration file according to the requirements of the resource you a creating. When you run [[Get-POSHOriginConfig|Get POSHOriginConfig]] against your configuration file, these secrets are resolved into PowerShell credential objects which are then passed to DSC when it compiles the configuration.

##Example Secrets

Secrets required by the **vSphere:VM** resource are **vCenter** and **Guest**.

```PowerShell
secrets = @{
    guestCredentials = @{
        resolver = 'pscredential'
        options = @{
            username = 'administrator'
            password = 'K33p1t53cR3tK33p1t5@fE'
        }
    }
    vCenterCredentials = @{
        resolver = 'passwordstate'
        options = @{
           endpoint = 'https://passwordstate.mydomain.com/api'
           credApiKey = '<your API key>'
           passwordId = 1234
        }
    }
}
```

Secrets required by the **NetScaler:VM** resource are: **credential**

```PowerShell
secrets = @{
    credential = @{
        resolver = 'pscredential'
        options = @{
            username = 'admin'
            password = '<your password>'
        }
    }
}
```
