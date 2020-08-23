# TextTools.StrTok Method 
 

String Token Function (works like in C/C++). Note: not thread-safe when used with SyncTok. Enclose in a class to make thread-safe.

**Namespace:**&nbsp;<a href="N_DataTools_Strings">DataTools.Strings</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public static string StrTok(
	string ScanString = "",
	string Token = "",
	bool SyncTok = false,
	bool SkipQuotes = false,
	string QuoteChar = """,
	string EscapeChar = "\"
)
```

**VB**<br />
``` VB
Public Shared Function StrTok ( 
	Optional ScanString As String = "",
	Optional Token As String = "",
	Optional SyncTok As Boolean = false,
	Optional SkipQuotes As Boolean = false,
	Optional QuoteChar As String = """,
	Optional EscapeChar As String = "\"
) As String
```


#### Parameters
&nbsp;<dl><dt>ScanString (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The string to scan.</dd><dt>Token (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The token/separator to use.</dd><dt>SyncTok (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Whether to use synchronized static storage (for use with BatchParse).</dd><dt>SkipQuotes (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Whether to skip over quoted text.</dd><dt>QuoteChar (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The quote character to use.</dd><dt>EscapeChar (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The character used to escape quotation marks.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a><br />

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Strings_TextTools">TextTools Class</a><br /><a href="N_DataTools_Strings">DataTools.Strings Namespace</a><br />