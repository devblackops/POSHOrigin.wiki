Reads and processes a POSHOrigin configuration file and returns the result as one or more PowerShell custom objects containing the required options that when passed to a POSHOrigin DSC resource can provision the infrastructure the DSC resource represents.

Parameters
----------

| Name          | Type           | Required  | Description
| :------------ |:---------------|:----------|:-----------|
| Path          | string[]       | True      | The relative or absolute path(s) of the configuration files or folders to be processed
| Recurse       | switch         | False     | Recursively process subfolders and files
| Verbose       | switch         | False     | Enables verbose output

Aliases
-----
**gpoc**

Examples
-------

Read the configuration contained in **vm_config.ps1** into a variable.
```PowerShell
$config = Get-POSHOriginConfig -Path '.\vm_config.ps1' -Verbose
```

Read all the configurations in folder **MyConfigs** into a variable.
```PowerShell
$configs = '.\MyConfigs' | Get-POSHOriginConfig -Verbose
```

Read the configurations **my_vm.ps1** and **my_vips** into a variable.
```PowerShell
$configs = '.\my_vm.ps1', 'my_vips.ps1' | Get-POSHOriginConfig -Verbose
```

Recursively read the configurations contained in the folder **my_configs**.
```PowerShell
$configs = '.\MyConfigs' | Get-POSHOriginConfig -Recurse -Verbose
```