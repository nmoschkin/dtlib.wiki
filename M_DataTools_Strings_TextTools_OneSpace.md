# TextTools.OneSpace Method 
 

Reduces extraneous spacing, and ensures only one space exists at any given place.

**Namespace:**&nbsp;<a href="N_DataTools_Strings">DataTools.Strings</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public static string OneSpace(
	string input,
	string spaceChars = "",
	bool PreserveQuotedText = true,
	char quoteChar = '"',
	char escapeChar = '\',
	bool Quick = true
)
```

**VB**<br />
``` VB
Public Shared Function OneSpace ( 
	input As String,
	Optional spaceChars As String = "",
	Optional PreserveQuotedText As Boolean = true,
	Optional quoteChar As Char = """C,
	Optional escapeChar As Char = "\"C,
	Optional Quick As Boolean = true
) As String
```


#### Parameters
&nbsp;<dl><dt>input</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The string to process.</dd><dt>spaceChars (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The characters to interpret as space characters.</dd><dt>PreserveQuotedText (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Whether to preserve multiple spaces within quoted text.</dd><dt>quoteChar (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank">System.Char</a><br />The quote character to use for determining the location of quoted text.</dd><dt>escapeChar (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank">System.Char</a><br />The escape character to use to recognize the escaping of quote characters.</dd><dt>Quick (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Whether to perform a quick search and replace. If this parameter is set to true, all other optional parameters are ignored.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a><br />Processed text.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Strings_TextTools">TextTools Class</a><br /><a href="N_DataTools_Strings">DataTools.Strings Namespace</a><br />