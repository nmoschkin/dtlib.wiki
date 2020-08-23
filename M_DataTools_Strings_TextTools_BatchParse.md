# TextTools.BatchParse Method 
 

A new implementation of BatchParse designed to be much faster (and thread-safe) See BatchParse(String, String, Boolean, Boolean, Char, Char, Boolean, Boolean, Boolean) for more information.

**Namespace:**&nbsp;<a href="N_DataTools_Strings">DataTools.Strings</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public static string[] BatchParse(
	string Scan,
	string Separator,
	bool SkipQuote = false,
	bool Unescape = false,
	char QuoteChar = '"',
	char EscapeChar = '\',
	bool WithToken = false,
	bool WithTokenIn = false,
	bool Unquote = false
)
```

**VB**<br />
``` VB
Public Shared Function BatchParse ( 
	Scan As String,
	Separator As String,
	Optional SkipQuote As Boolean = false,
	Optional Unescape As Boolean = false,
	Optional QuoteChar As Char = """C,
	Optional EscapeChar As Char = "\"C,
	Optional WithToken As Boolean = false,
	Optional WithTokenIn As Boolean = false,
	Optional Unquote As Boolean = false
) As String()
```


#### Parameters
&nbsp;<dl><dt>Scan</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />String to scan</dd><dt>Separator</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Separator string</dd><dt>SkipQuote (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Whether to ignore separator strings within the quoted blocks.</dd><dt>Unescape (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Whether to unescape quotes.</dd><dt>QuoteChar (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank">System.Char</a><br />Quote character to use.</dd><dt>EscapeChar (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank">System.Char</a><br />Escape character to use.</dd><dt>WithToken (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Include the token in the return array.</dd><dt>WithTokenIn (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Attach the token to the beginning of every string separated by a token (except for string 0). Requires WithToken to also be set to True.</dd><dt>Unquote (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Unquote quoted strings.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a>[]<br />An array of strings.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Strings_TextTools">TextTools Class</a><br /><a href="N_DataTools_Strings">DataTools.Strings Namespace</a><br />