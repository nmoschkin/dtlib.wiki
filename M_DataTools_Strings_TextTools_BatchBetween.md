# TextTools.BatchBetween Method 
 

Batches TextBetween calls, and separates all text before, between, and after each separator pair.

**Namespace:**&nbsp;<a href="N_DataTools_Strings">DataTools.Strings</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public static string[] BatchBetween(
	string subject,
	string startString,
	string stopString,
	bool withTokens = false,
	bool trimStrings = true
)
```

**VB**<br />
``` VB
Public Shared Function BatchBetween ( 
	subject As String,
	startString As String,
	stopString As String,
	Optional withTokens As Boolean = false,
	Optional trimStrings As Boolean = true
) As String()
```


#### Parameters
&nbsp;<dl><dt>subject</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The string to scan.</dd><dt>startString</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The starting string.</dd><dt>stopString</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The stopping string.</dd><dt>withTokens (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Return tokens in array.</dd><dt>trimStrings (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Trim returned strings.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a>[]<br />Array of strings.

## See Also


#### Reference
<a href="T_DataTools_Strings_TextTools">TextTools Class</a><br /><a href="N_DataTools_Strings">DataTools.Strings Namespace</a><br />