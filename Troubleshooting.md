#### Why is my PowerShell provider not listed from Get-PackageProvider?
Try the following:

1) `Get-PackageProvider -ListAvailable`

This will show you the list of available providers on your machine. If your provider is in this list, run
`Import-PackageProvider -Name <MyProviderName> -Verbose`

2) If your provider does not show up in `Get-PackageProvider -ListAvailable`, it may be because the provider is not signed. In that case, try relaxing your execution policy with `Set-ExecutionPolicy`. After that, repeat step 1.

#### Why do my PowerShell functions return incorrect values sometimes?

If you are using a version of PackageManagement that is released before WMF5.0 RTM, then this may be caused by the use of Write-Verbose, Write-Debug, Write-Warning and Write-Error cmdlets in your functions. To fix this issue, use `$null = Write-Verbose <your string>` instead of `Write-Verbose <your string>`.



