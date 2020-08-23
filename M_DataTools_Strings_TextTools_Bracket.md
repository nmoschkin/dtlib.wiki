# TextTools.Bracket Method 
 

Get all text within the first occurance of a specified bracket set. Discards text outside.

**Namespace:**&nbsp;<a href="N_DataTools_Strings">DataTools.Strings</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public static string Bracket(
	string szText,
	ref int startIndex = 0,
	ref int newIndex = 0,
	string BracketPair = "()",
	ref string ErrorText = null
)
```

**VB**<br />
``` VB
Public Shared Function Bracket ( 
	szText As String,
	Optional ByRef startIndex As Integer = 0,
	Optional ByRef newIndex As Integer = 0,
	Optional BracketPair As String = "()",
	Optional ByRef ErrorText As String = Nothing
) As String
```


#### Parameters
&nbsp;<dl><dt>szText</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />String to scan.</dd><dt>startIndex (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />Index in the string at which to start scanning.</dd><dt>newIndex (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />Receives the index of the first character after the closing bracket.</dd><dt>BracketPair (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Bracket pair (must consist of exactly 2 characters, for other division pairs, use <a href="M_DataTools_Strings_TextTools_TextBetween">TextBetween(String, String, String, Int32)</a>.)</dd><dt>ErrorText (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br /></dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a><br />The text inside the first complete bracket, excluding the outer-most pair.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Strings_TextTools">TextTools Class</a><br /><a href="N_DataTools_Strings">DataTools.Strings Namespace</a><br />