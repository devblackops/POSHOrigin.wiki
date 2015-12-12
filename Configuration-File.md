The POSHOrigin configuration file is where you define your resources to be evaluated by POSHOrigin. These configuration files will be read and translated into DSC configurations that get applied either to your local machine, or to a provisioning machine into order to provision infrastructure.

You define your resources in the configuration file by adding a 'resource' block for each resource you want to provision. 

**Single resource in file**

###### my_folder.ps1

```PowerShell
resource 'example:folder' 'folder01' @{
    description = 'this is an example folder'
    ensure = 'present'
    path = 'c:\'
}
```

**Multiple resources in a file**

###### create_folders.ps1

```PowerShell
resource 'example:folder' 'folder01' @{
    description = 'this is an example folder'
    ensure = 'present'
    path = 'c:\'
}
```

```PowerShell
resource 'example:folder' 'folder02' @{
    description = 'this is another example folder'
    ensure = 'present'
    path = 'c:\'
}
```