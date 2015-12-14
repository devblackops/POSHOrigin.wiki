You can test your infrastructure for compliance against your configuration by calling the [[Invoke-POSHOrigin|Invoke POSHOrigin]] function with the **-WhatIf** switch. Internally, POSHOrigin will execute the **Test-DscConfiguration** DSC cmdlet against the MOF file that is compiled. 

**NO RESOURCES WILL BE CREATED, DELETED, OR MODIFIED** when using the **-WhatIf** switch.

See [[Invoke-POSHOrigin|Invoke POSHOrigin]] for more information.

##Examples

```PowerShell
$myConfig = Get-POSHOriginConfig -Path '.\vm_config.ps1' -Verbose
Invoke-POSHOrigin -ConfigData $myConfig -Verbose -WhatIf
```

```PowerShell
Get-POSHOriginConfig -Path '.\vm_config.ps1' -Verbose | Invoke-POSHOrigin -Verbose -WhatIf
```

```PowerShell
gpoc . -Verbose | ipo -Verbose -WhatIf
```