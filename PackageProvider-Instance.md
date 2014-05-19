### PackageProvider Instance class

The PackageProvider Instance is returned from a call to the [PackageManagementInterface] .

``` c#
public class PackageProvider {
	public void AddPackageSource(string name, string location, bool trusted, Callback c);
	public void RemovePackageSource(string name, Callback c);
	public bool IsValidPackageSource(string packageSource, Callback c);
	public bool IsTrustedPackageSource(string packageSource, Callback c);

 	public IEnumerable<SoftwareIdentity> FindPackageByUri(Uri u, Callback c);
	public IEnumerable<SoftwareIdentity> FindPackageByFile(string filename, Callback c);
	public IEnumerable<SoftwareIdentity> FindPackage(string name, string requiredVersion, string minimumVersion, string maximumVersion, Callback c);

	public IEnumerable<SoftwareIdentity> GetInstalledPackages(string name, Callback c);
	public IEnumerable<SoftwareIdentity> InstallPackage(SoftwareIdentity softwareIdentity, Callback c);
	public IEnumerable<SoftwareIdentity> UninstallPackage(SoftwareIdentity softwareIdentity, Callback c);
	public IEnumerable<SoftwareIdentity> GetPackageDependencies(string fastPath, Callback c);

	public IEnumerable<OptionDefinition> GetOptionDefinitons(OptionCategory operation, Callback c);

	public IEnumerable<PackageSource> GetPackageSources(Callback c);
	public bool DownloadPackage(string fastPath, string location, Callback c);
	
}
```

PowerShell consumers should pass the `$request` object as the value for the `callback` parameter.  

| Property | Type | Description |
| -------| ------- | ---------------------------|
|``| `` |  .|
