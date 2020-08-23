# TextTools.Filter Method 
 

Filters text using odd pairs of characters, when the beginning and end bounds have different constituents.

**Namespace:**&nbsp;<a href="N_DataTools_Strings">DataTools.Strings</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public static string[] Filter(
	string Text,
	string FilterPair = """,
	string Escape = "\",
	ref bool FirstIsFilter = false,
	bool OnlyBetween = false
)
```

**VB**<br />
``` VB
Public Shared Function Filter ( 
	Text As String,
	Optional FilterPair As String = """,
	Optional Escape As String = "\",
	Optional ByRef FirstIsFilter As Boolean = false,
	Optional OnlyBetween As Boolean = false
) As String()
```


#### Parameters
&nbsp;<dl><dt>Text</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The text to filter.</dd><dt>FilterPair (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Exactly 2 characters that represent the pair to filter.</dd><dt>Escape (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Escape character to use.</dd><dt>FirstIsFilter (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Receives a value indicating that the first character of the input text was an opening filter character.</dd><dt>OnlyBetween (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />\[Missing <param name="OnlyBetween"/> documentation for "M:DataTools.Strings.TextTools.Filter(System.String,System.String,System.String,System.Boolean@,System.Boolean)"\]</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a>[]<br />Filtered text.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Strings_TextTools">TextTools Class</a><br /><a href="N_DataTools_Strings">DataTools.Strings Namespace</a><br />