You can exectute your POSHOrigin configuration by calling the [[Invoke-POSHOriginConfig|Invoke POSHOriginConfig]] function. Internally, POSHOrigin will execute the **Start-DscConfiguration** DSC cmdlet against the MOF file that is compiled. 

**RESOURCES WILL BE CREATED, DELETED, OR MODIFIED**. You should run Invoke-POSHOriginConfig with the **-WhatIf** prior to this in order to get an idea of changes will occur.

See [[Invoke-POSHOriginConfig|Invoke POSHOriginConfig]] for more information.

##Examples

```PowerShell
$myConfig = Get-POSHOriginConfig -Path '.\vm_config.ps1' -Verbose
Invoke-POSHOriginConfig -ConfigData $myConfig -Verbose
```

```PowerShell
Get-POSHOriginConfig -Path '.\vm_config.ps1' -Verbose | Invoke-POSHOriginConfig -Verbose
```

```PowerShell
gpoc . -Verbose | ipo -Verbose
```