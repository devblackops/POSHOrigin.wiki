The following simple steps are required in order to start using POSHOrigin.

1. **Download Windows Management Framework 5 Production Preview**

   POSHOrigin uses class based DSC resources therefore PowerShell 5 is required. This is only required on the machine that is executing the configuration.

   If you have Chocolatey already installed on your machine, just run the following to install WMF 5.

   ```PowerShell
   choco install powershell -pre
   ```

   To install Chocoletey, run the following:

   ```PowerShell
   iex ((new-object net.webclient).DownloadString('https://chocolatey.org/install.ps1'))
   ```

   If you want to install WMF 5 manually, use this [link](https://www.microsoft.com/en-us/download/details.aspx?id=48729).

2. **Download POSHOrigin**

3. **Verify the module**

4. **Initialize POSHOrigin**