Reads and processes a POSHOrigin configuration file and returns the result as one or more PowerShell custom objects containing the required options that when passed to a POSHOrigin DSC resource can provision the infrastructure the DSC resource represents.

PARAMETERS
----------

| Name          | Type           | Required  | Description
| :------------ |:---------------|:----------|:-----------|
| Path          | string[]       | True      | The relative or absolute path(s) of the configuration files or folders to be processed.
| Recurse       | switch         | False     | Recursively process subfolders and files.

EXAMPLE
-------

```PowerShell

```