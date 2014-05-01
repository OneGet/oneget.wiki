### DynamicOption class

``` c#
public class DynamicOption {
    public OptionCategory Category { get; set; }
    public OptionType Type { get; set; }
    public string Name { get; set; }
    public bool IsRequired { get; set; }
    public IEnumerable<string> PossibleValues {get; set;}
}
```

Dynamic Options are specified for a given category:

| Value | Purpose |
| ------- | ---------------------------|
|`Category`| The operation that the dynamic option is for |
|`Type`| the data type for the option |
|`Name`| the option name. This is exposed to the end user. |
|`IsRequired`| indicates that this option is required for this operation. If not present, the host should not proceed. |
|`PossibleValues`| a collection of possible values the user is permitted to specify. |



