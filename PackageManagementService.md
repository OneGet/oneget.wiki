### PackageManagementService class

``` c#
public class PackageManagementService {
	public IEnumerable<string> PackageProviderNames {get;}
    public IEnumerable<PackageProvider> PackageProviders {get;}

	public PackageProvider SelectProviderByName(string providerName);
	public IEnumerable<PackageProvider> SelectProvidersByFeature(string featureString);  
}
```
<!-- 	public IEnumerable<PackageProvider> SelectProvidersBySource(string providerName, IEnumerable<string> sourceNames);  
 -->

PowerShell Example
``` powershell

    # special case: make sure that nuget is bootstrapped automagically 
	$request.PackageManagementService.SelectProviderByName("NuGet");

	$providers = $request.PackageManagementService.SelectProvidersByFeature( "supports-powershellget-packages");

	for-eachObject $providers  {
		packages = $_.FindPackages( ... );
		for-eachObject $providers  {
			Write-Out $_
		} 
	}

```

<!-- ------------------------------------------------------------------------ -->
### Property: `PackageProviderNames`
#### Description
Returns a collection with the names of all the registered `PackageProvider` instances.

#### Return Value
An `IEnumerable<string>` with the names of all the registered `PackageProvider` instances.

#### Exceptions 
Not expected to throw exceptions.

<!-- ------------------------------------------------------------------------ -->
### Property: `PackageProviders`
#### Description
Returns a collection with the instances of all the registered `PackageProvider`s.

see [[PackageProvider Instance|PackageProvider-Instance]]

#### Return Value
An `IEnumerable<PackageProvider>` with all the registered `PackageProvider` instances.

#### Exceptions 
Not expected to throw exceptions.


<!-- ------------------------------------------------------------------------ -->
### Method: `SelectProviderByName`
#### Description
Returns a single `PackageProvider` instance that matches the given providerName. 

see [[PackageProvider Instance|PackageProvider-Instance]]

#### Example
``` c#
PackageProvider SelectProviderByName(string providerName)
``` 

#### Return Value
Returns a single PackageProvider instance that matches the given providerName.

If the caller passes in `null`, an empty string, or a provider with no match, `null` is returned.  

#### Exceptions 
Not expected to throw an exception.

<!-- ------------------------------------------------------------------------ -->
### Method: `SelectProvidersBySource`
#### Description
Returns a collection of `PackageProvider` instances that matches the given providerName and sources. 

see [[PackageProvider Instance|PackageProvider-Instance]]

#### Example
``` c#
IEnumerable<PackageProvider> SelectProvidersBySource(string providerName, IEnumerable<string> sources)
``` 

#### Return Value
Returns a collection of `PackageProvider` instances that matches the given providerName and sources.

If there are no matches found given the critetria, an empty collection is returned.  

#### Exceptions 
Not expected to throw an exception.

<!-- ------------------------------------------------------------------------ -->
### Method: `SelectProvidersByFeature`
#### Description
Returns a collection of `PackageProvider` instances that all report implementing a given feature. 

see [[PackageProvider Instance|PackageProvider-Instance]]

#### Example
``` c#
IEnumerable<PackageProvider> SelectProvidersByFeature(string feature)
``` 

#### Return Value
Returns a collection of `PackageProvider` instances that matches the given providerName and sources.

If there are no matches found given the critetria, an empty collection is returned.  

#### Exceptions 
Not expected to throw an exception.