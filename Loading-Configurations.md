You load POSHOrigin configurations by calling the Get-POSHOriginConfig function and specifying the file, files, or folder to process. You can recursively process subfolders as well. Get-POSHOriginConfig returns one or more custom objects that can then be converted into DSC configurations.

See [Get-POSHOriginConfig](https://github.com/devblackops/POSHOrigin/wiki/Get-POSHOriginConfig) for more information.

```PowerShell
$myConfig = Get-POSHOriginConfig -Path .\myFolder.ps1 -Verbose
```

```PowerShell
$myConfigs = '.\myfile1.ps1', 'myfile2.ps1' | Get-POSHOriginConfig -Verbose
```

```PowerShell
$myConfigs = Get-POSHOriginConfig -Path . -Recurse -Verbose
```