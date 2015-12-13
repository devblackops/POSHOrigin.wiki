The steps below will get you up and running with POSHOrigin.

1. **Setup**

   Run through the setup / initialization of POSHOrigin by following this [[guide|setup]].

2. **Create a configuration**

   We're going to create a simple configuration using the example DSC resources included in the POSHOrigin module. These resources (**example:folder** and **example:file**) create or delete files and folders. I know what you're thinking, "Big deal, I can do that with DSC already." In your head, just replace file or folder with **virtual machine** or **DNS record** and you'll get the idea. 

   The real power comes when you use custom DSC resources to provision **REAL** infrastructure.

   Create the file called **example.ps1** under **$env:userprofile\\.poshorigin\configs\** with the following contents:

   ```PowerShell
   resource 'example:folder' 'folder01' @{
       description = 'this is an example folder'
       ensure = 'present'
       path = 'c:\'
   }
   ```

3. **Load a configuration**

   Now lets read in this configuration by running the following commands:

   ```PowerShell
   cd $env:userprofile\.poshorigin\configs
   $config = Get-POSHOriginConfig -Path '.\example.ps1' -Verbose
   ```

4. **Exploring the configuration**

   Get-POSHOriginConfig returned an object called **$config**. Take a look at that variable to see what we have.

5. **Test a configuration**

   Now let's test that are "infrastructure" (really just a folder in this case) is compliance with our configuration.

   ```PowerShell
   $config | Invoke-POSHOriginConfig -Verbose -WhatIf
   ```

6. **Execute a configuration**
   
   Based on the test above, our "infrastructure" is not compliant. Let's make it so!

   ```PowerShell
   $config | Invoke-POSHOriginConfig -Verbose
   ```
   We should see that POSHOrigin compiled a DSC configuration and applied it to our machine. The POSHOrigin example resource **'example:folder'** was executed and created a folder called **'c:\folder01'**.

7. **Use a defaults file**

7. **Use a configuration snippet**