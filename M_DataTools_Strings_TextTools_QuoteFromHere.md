# TextTools.QuoteFromHere Method 
 

Function to retrieve a quote from a string of data. The quote character must be: exactly one before, exactly at, or anywhere after the location specified by 'Pos'. Text outside of the first quoted string is discarded.

**Namespace:**&nbsp;<a href="N_DataTools_Strings">DataTools.Strings</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public static string QuoteFromHere(
	string StrData,
	long Pos,
	string QuoteChar = """,
	string EscapeChar = "\",
	bool WithQuotes = false
)
```

**VB**<br />
``` VB
Public Shared Function QuoteFromHere ( 
	StrData As String,
	Pos As Long,
	Optional QuoteChar As String = """,
	Optional EscapeChar As String = "\",
	Optional WithQuotes As Boolean = false
) As String
```


#### Parameters
&nbsp;<dl><dt>StrData</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The string to scan.</dd><dt>Pos</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int64" target="_blank">System.Int64</a><br />The position to begin scanning.</dd><dt>QuoteChar (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The quote character to use.</dd><dt>EscapeChar (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The escape character to use.</dd><dt>WithQuotes (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Return the string in quotes.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a><br />

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Strings_TextTools">TextTools Class</a><br /><a href="N_DataTools_Strings">DataTools.Strings Namespace</a><br />