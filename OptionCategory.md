### OptionCategory enumeration

``` c#
public enum OptionCategory {
    FindPackage = 0, 
    GetPackage = 1,

    InstallPackage = 3
    UninstallPackage = 4
 
    Source = 5,
}
```

Dynamic Options are specified for a given category:

| Value | Purpose |
| ------- | ---------------------------|
|`FindPackage`| When the host is presenting options for a finding packages |
|`GetPackage`| When the host is presenting options for a getting installed packages |
|`InstallPackage`| When the host is presenting options installing a package |
|`UninstallPackage`| When the host is presenting options for uninstalling a package |
|`Source`| When the host is presenting options for selecting/editing a package source |

