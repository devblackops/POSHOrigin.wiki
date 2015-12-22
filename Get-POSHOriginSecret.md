Returns a PowerShell credential object using a given resolver name and options.

Parameters
----------

| Name          | Type           | Required  | Description
| :------------ |:---------------|:----------|:-----------|
| Resolver      | string         | True      | The name of the credential resolver to use
| Options       | hashtable      | True      | Hashtable of options that the resolver will use to translate into a credential object

Aliases
-------
**gpos**

Examples
--------

```PowerShell
resource 'vsphere:virtualmachine' 'USH-D-CNV-SQL2' @{
    defaults = '.\defaults.psd1'
    ###
    # Other options omitted for brevity
    ###
    vcenterCredentials = gpos 'pscredential' @{
        username = 'columbia\da-bolin'
        password = 'C00rdin8tor'
    }
}
```

