Resolves a credential object using [ClickStudio's](http://www.clickstudios.com.au/) PasswordState vault.

PARAMETERS
----------

| Name          | Type           | Required  | Description
| :------------ |:---------------|:----------|:-----------|
| Endpoint      | string         | True      | API endpoint for PasswordState vault
| CredApiKey    | string         | True      | The API key that has at least READ access to the given PasswordId
| PasswordId    | int            | True      | The ID of the PasswordState entry to resolve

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