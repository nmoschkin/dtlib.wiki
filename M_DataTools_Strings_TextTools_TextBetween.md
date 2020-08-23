# TextTools.TextBetween Method 
 

Finds and returns the first occurrence of text between startString and stopString

**Namespace:**&nbsp;<a href="N_DataTools_Strings">DataTools.Strings</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public static string TextBetween(
	string subject,
	string startString,
	string stopString,
	ref int startIndex = -1
)
```

**VB**<br />
``` VB
Public Shared Function TextBetween ( 
	subject As String,
	startString As String,
	stopString As String,
	Optional ByRef startIndex As Integer = -1
) As String
```


#### Parameters
&nbsp;<dl><dt>subject</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The text to process.</dd><dt>startString</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The starting string to scan.</dd><dt>stopString</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The ending string to scan.</dd><dt>startIndex (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />The index at which to start scanning.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a><br />The first occurrence of text between two seperator strings.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Strings_TextTools">TextTools Class</a><br /><a href="N_DataTools_Strings">DataTools.Strings Namespace</a><br />