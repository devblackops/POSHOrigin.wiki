What is a resolver?
-------------------

Resolvers are various methods POSHOrigin can use to create a PowerShell credential object from data in the configuration file. These credentials are then passed to the DSC resource when it is compiled. Using resolvers, sensitive data like usernames / passwords can be stored separately from the configuration and pulled in when the configuration file is read.

Currently, POSHOrigin supports the following resolvers:

- **PasswordState**

  Resolves a credential object using [ClickStudio's](http://www.clickstudios.com.au) PasswordState vault.
- **ProtectedData**

  Resolves a credential object using the [ProtectedData](https://github.com/dlwyatt/ProtectedData) PowerShell module. **IN DEVELOPMENT**
- **PSCredential**

  Resolves a credential object using a plain text username and password. **USE ONLY FOR TESTING!**

EXAMPLE
-------

```PowerShell
resource 'vsphere:vm' 'VM01' @{
    ensure = 'present'
    description = 'Test VM'
    ###
    # Other options omitted from brevity
    ###
    secrets = @{            
        vCenter = @{
            resolver = 'passwordstate'
            options = @{
                endpoint = 'https://passwordstate.local/api'
                credApiKey = '<your API key>'
                passwordId = 1234
            }
        }
        guest = @{
            resolver = 'pscredential'
            options = @{
                username = 'administrator'
                password = '<your password>'
            }
        }
    }
}
```