# TextTools.CamelCase Method 
 

Convert spaced or underscored lines to camel case. This function is an alias for TitleCase.

**Namespace:**&nbsp;<a href="N_DataTools_Strings">DataTools.Strings</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public static string CamelCase(
	string input,
	bool stripSpaces = false,
	bool noDecaps = false
)
```

**VB**<br />
``` VB
Public Shared Function CamelCase ( 
	input As String,
	Optional stripSpaces As Boolean = false,
	Optional noDecaps As Boolean = false
) As String
```


#### Parameters
&nbsp;<dl><dt>input</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The input text</dd><dt>stripSpaces (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Strip spaces and present a camel-case version of the string.</dd><dt>noDecaps (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Do not decapitalize already capitalized characters if they occur alone.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a><br />A newly formatted string

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Strings_TextTools">TextTools Class</a><br /><a href="N_DataTools_Strings">DataTools.Strings Namespace</a><br />