POSHOrigin modules are a way to define a set of resource configurations as a single unit. Modules can be used to create reusable packages of resources and also allow logic to be included in the module to produce resources based on provided inputs. They are also useful for resource organization.

A POSHOrigin module is essentially just a folder with one or more files containing POSHOrigin resource definitions. It's possible to organize a module in many different ways.

## Module example
To create a new module, create a folder with one or more POSHOrigin resources in .ps1 files. In this example, we will create a module called **MyModule** that will include resources to create folders and/or files.

* MyModule\
  * folders.ps1
  * files.ps1

##### folders.ps1
```powershell
resource 'poshorigin:poshfolder' 'folder01' @{
    description = 'this is an example folder'
    ensure = 'present'
    path = 'c:\'
}
```

##### files.ps1
```powershell
resource 'poshorigin:poshfile' 'file1' @{
    name = 'file1.txt'
    description = 'this is an example file'
    ensure = 'present'
    path = 'c:\folder01'
    contents = 'this is some content'
    dependson = '[poshfolder]folder01'
}

resource 'poshorigin:poshfile' 'file2' @{
    name = 'file2.txt'
    description = 'this is another example file'
    ensure = 'present'
    path = 'c:\folder01'
    contents = 'this is some more content'
    dependson = '[poshfolder]folder01'
}
```

To use this module, create your main POSHOrigin file outside the module directory and include this code:
##### MyResources.ps1
```powershell
module 'MyModule' @{
    source = '.\MyModule'
}
```

When you read in the configuration from **MyResources.ps1**. POSHOrigin will load all the files included in the module as well.
```powershell
$resources = Get-POSHOriginConfig -Path .\MyResources.ps1 -Verbose
```

# Source
The only required properties when calling a module are an arbitrary name to give the module definition, and the source property which tells POSHOrigin where to find the module. The source property can be a folder/file path that is accessible by the user (this can be a local or remote SMB path) or can be a URL to a git repository. In the case of a git URL, **git.exe** must be installed on the system and be included in **$env:path**.