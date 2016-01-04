Example resource that manages a folder.

Parameters
----------

| Name            | Type         | Required | Description
| :---------------|:-------------|:---------|:-----------|
| Name            | string       | True     | Name of folder to create
| Ensure          | string       | False    | Denotes if resource should exist or not exist.
| Path            | string       | True     | Parent path the folder should exist in

###### my_folder.ps1

```PowerShell
resource 'POSHOrigin:POSHFolder' 'folder01' @{
    ensure = 'Present'
    path = 'c:\'
}