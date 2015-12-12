Provisions a VMware vSphere VM from a VM template and optionally installs Chef on the VM after deployment. 

PARAMETERS
----------

| Name                 | Type        | Required | Description
| :--------------------|:------------|:---------|:-----------|
| Name                 | string      | True     | Name of VM to create
| Ensure               | string      | False    | Denotes if resource should exist or not exist.
| vCenter              | string      | True     | FQDN of the vCenter to connect to
| VMTemplate           | string      | True     | Name of VM template to deploy from
| CustomizationSpec    | string      | True     | Name of customization specification to apply to VM
| TotalvCPU            | int         | True     | Total number of vCPUs
| CoresPerSocket       | int         | True     | Number of Cores per virtual socket
| vRAM                 | int         | True     | Total vRAM in GB
| Datacenter           | string      | True     | Name of virtual datacenter for VM
| Cluster              | string      | True     | Name of cluster to deploy VM into
| InitialDatastore     | string      | True     | Name of datastore or datastore cluster to deploy VM in
| PowerOnAfterCreation | bool        | False    | Indicates if VM should be powered on after creation. Default is **True**
| Disks                | hashtable[] | False    | Array of disks to provision on VM [[see Disks](https://github.com/devblackops/POSHOrigin/wiki/vSphere:VM#disks)]
| Networks             | hashtable[] | True     | Array of NICs to apply to VM [[see Networks](https://github.com/devblackops/POSHOrigin/wiki/vSphere:VM#networks)]
| Provisioners         | hashtable[] | False    | Array of provisioners to apply on VM after deployment [[see provisioners](https://github.com/devblackops/POSHOrigin/wiki/vSphere:VM#provisioners)]
| Secrets              | hashtable[] | True     | Array of PS credentials needed for deployment [[see Secrets](https://github.com/devblackops/POSHOrigin/wiki/vSphere:VM#secrets)]

###Disks


###Networks


###Provisioners


###Secrets

EXAMPLE
-------

###### vm_config.ps1

```PowerShell
resource 'vsphere:vm' 'VM01' @{
    ensure = 'present'
    description = 'Test VM'
    vCenter = 'vcenter01.local'
    datacenter = 'datacenter01'
    cluster = 'cluster01'
    vmTemplate = 'W2K12_R2_Std'
    customizationSpec = 'W2K12_R2'
    powerOnAfterCreation = $true
    totalvCPU = 2
    coresPerSocket = 1
    vRAM = 4
    initialDatastore = 'datastore01'
    networks = @{
        portGroup = 'VLAN_500'
        ipAssignment = 'Static'
        ipAddress = '192.168.100.100'
        subnetMask = '255.255.255.0'
        defaultGateway = '192.168.100.1'
        dnsServers = @('192.168.50.50','192.168.50.60')
    }
    disks = @(
        @{
            name = 'Hard disk 1'
            sizeGB = 50
            type = 'flat'
            format = 'Thick'
            volumeName = 'C'
            volumeLabel = 'NOS'
            blockSize = 4096
        }
    )
    secrets = @{            
        vCenter = @{
            resolver = 'pscredential'
            options = @{
                username = '<your vcenter username>'
                password = '<your password here>'
            }
        }
        guest = @{
            resolver = 'pscredential'
            options = @{
                username = 'administrator'
                password = '<your password here>'
            }
        }
    }
}
```