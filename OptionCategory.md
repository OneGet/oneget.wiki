### OptionCategory enumeration

``` c#
public enum OptionCategory {
    Package = 0, 
    Source = 2,
    Install  = 3
}
```

Dynamic Options are specified for a given category:

| Value | Purpose |
| ------- | ---------------------------|
|`Package`| When the host is presenting options for a finding packages |
|`Install`| When the host is presenting options for Install/Uninstall/Get-InstalledPackage a package |
|`Source`| When the host is presenting options for selecting/editing a package source |

