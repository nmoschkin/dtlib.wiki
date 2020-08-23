# SharedProp.NameToSharedProp(*T*) Method (String, Type, Boolean)
 

Returns an object whose value corresponds to a named value of its own (or another type's) shared members.

**Namespace:**&nbsp;<a href="N_DataTools_Strings">DataTools.Strings</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public static T NameToSharedProp<T>(
	string value,
	Type altReference = null,
	bool caseSensitive = true
)
where T : new()

```

**VB**<br />
``` VB
Public Shared Function NameToSharedProp(Of T As New) ( 
	value As String,
	Optional altReference As Type = Nothing,
	Optional caseSensitive As Boolean = true
) As T
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The name of the value to seek.</dd><dt>altReference (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">System.Type</a><br />Alternate reference type.</dd><dt>caseSensitive (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Specifies whether the search is case-sensitive.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>A type that can be instantiated.</dd></dl>

#### Return Value
Type: *T*<br />

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Strings_SharedProp">SharedProp Class</a><br /><a href="Overload_DataTools_Strings_SharedProp_NameToSharedProp">NameToSharedProp Overload</a><br /><a href="N_DataTools_Strings">DataTools.Strings Namespace</a><br />