Provisions a Citrix NetScaler load balancer server entry.

Parameters
----------

| Name            | Type         | Required | Description
| :---------------|:-------------|:---------|:-----------|
| Name            | string       | True     | Name of server to create
| Ensure          | string       | False    | Denotes if resource should exist or not exist.
| NetScalerFQDN   | string       | False    | FQDN of the NetScaler to create the resource on
| Credential      | pscredential | False    | Credential to authenticate with the NetScaler with. **AdminUser** object in the **secrets** section.
| IPAddress       | string       | False    | IP address of the server entry
| Comments        | string       | False    | Comments associated with entry
| TrafficDomainId | int          | False    | Traffic domain for entry
| State           | string       | False    | State of the entry. **ENABLED**, **DISABLED**

Example
-------

###### my_ns_resource.ps1

```PowerShell
resource 'NetScaler:LBServer' 'VM01' @{
    description = 'this is a comment'
    ipAddress = '192.168.100.200'
    netScalerFQDN = '<NetScaler FQDN>'
    secrets = @{
        adminUser = @{
            resolver = 'pscredential'
            options = @{
                username = 'admin'
                password = '<your password>'
            }
        }
    }
}
```