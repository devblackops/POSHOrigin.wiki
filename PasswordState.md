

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
        ...
    }
}
```