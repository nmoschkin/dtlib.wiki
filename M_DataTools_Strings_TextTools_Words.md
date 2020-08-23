# TextTools.Words Method 
 

Returns all words in a string as an array of strings.

**Namespace:**&nbsp;<a href="N_DataTools_Strings">DataTools.Strings</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public static string[] Words(
	string Text,
	string SepChars = null,
	string AdditionalSepChars = null,
	bool SkipQuotes = false,
	bool Unescape = false,
	string QuoteChar = """,
	string EscapeChar = "\"
)
```

**VB**<br />
``` VB
Public Shared Function Words ( 
	Text As String,
	Optional SepChars As String = Nothing,
	Optional AdditionalSepChars As String = Nothing,
	Optional SkipQuotes As Boolean = false,
	Optional Unescape As Boolean = false,
	Optional QuoteChar As String = """,
	Optional EscapeChar As String = "\"
) As String()
```


#### Parameters
&nbsp;<dl><dt>Text</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Text to split.</dd><dt>SepChars (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Separator characters to use.</dd><dt>AdditionalSepChars (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Any additional separator characters to use.</dd><dt>SkipQuotes (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Skip over quoted text.</dd><dt>Unescape (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Unescape quoted text.</dd><dt>QuoteChar (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Quote character to use.</dd><dt>EscapeChar (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Escape character to use.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a>[]<br />Array of strings.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Strings_TextTools">TextTools Class</a><br /><a href="N_DataTools_Strings">DataTools.Strings Namespace</a><br />