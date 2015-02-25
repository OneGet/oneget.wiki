## OneGet in action

``` powershell
PS C:\> Import-Module .\OneGet.psd1
PS C:\> Get-Command -Module OneGet
 
CommandType     Name                                               ModuleName
-----------     ----                                               ----------
Cmdlet          Find-Package                                       OneGet
Cmdlet          Get-Package                                        OneGet
Cmdlet          Get-PackageProvider                                OneGet
Cmdlet          Get-PackageSource                                  OneGet
Cmdlet          Install-Package                                    OneGet
Cmdlet          Register-PackageSource                             OneGet
Cmdlet          Save-Package                                       OneGet
Cmdlet          Set-PackageSource                                  OneGet
Cmdlet          Uninstall-Package                                  OneGet
Cmdlet          Unregister-PackageSource                           OneGet
```

### Get a list of package providers

``` powershell
PS C:\> Get-PackageProvider

Name                     Version    Features                                  DynamicOptions
----                     -------    --------                                  --------------
ARP                      1.0.0.0    {}                                        {IncludeWindowsInstaller}
msi                      1.0.0.0    {[file-extensions, System.Collections.... {AdditionalArguments}
Chocolatey               2.8.3.6    {[uri-schemes, System.Collections.Gene... {SkipDependencies, ContinueOnFailure, ...
NuGet                    2.8.3.6    {[supports-powershell-modules, System.... {Destination, SkipDependencies, Contin...
PSModule                 1.0.0.0    {[supports-powershell-modules, System.... {OneGetProvider, Location, InstallUpda... 
```

### Get a list of registered package sources

``` powershell
PS C:\> Get-PackageSource -Provider chocolatey

Name                             ProviderName     IsTrusted  IsRegistered IsValidated  Location
----                             ------------     ---------  ------------ -----------  --------
chocolatey                       Chocolatey       False      True         False        http://chocolatey.org/api/v2/ 
```

### Discover some packages
``` powershell
PS C:\> Find-Package -Name zoomit -AllVersions
 
Name         Version     Status      Source         Summary                                                    
----         -------     ------      ------         -------                                                     
zoomit       4.42        Available   chocolatey     ZoomIt is a screen zoom and... 
zoomit       4.5         Available   chocolatey     ZoomIt is a screen zoom and... 
zoomit       4.50        Available   chocolatey     ZoomIt is a screen zoom and...
```

### Install a package
``` powershell
PS C:\> Install-Package -Name zoomit
 
Name           Version     Status      Source        Summary                       
----           -------     ------      ------         -------                      
zoomit         4.50        Installed   chocolatey     ZoomIt is ascreen zoom and...
```

### Show what packages are installed
``` powershell
PS C:\> Get-Package
 
Name           Version     Status       Source        Summary                                                    
----           -------     ------       ------         -------                                                    
cyg-get        1.1.1       Installed    Local File     A utility to install Cygwin...
zoomit         4.50        Installed    Local File     ZoomIt is ascreen zoom and...
```

(another way to show it:)
``` powershell
PS C:\> Get-Package | Format-Table Status,Name,Version -AutoSize
 
Status    Name    Version
------    ----    -------
Installed cyg-get 1.1.1
Installed zoomit  4.50 
```