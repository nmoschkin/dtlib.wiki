# TextTools.SpaceOperators Method 
 

Space out operators in preparation for mathematical parsing.

**Namespace:**&nbsp;<a href="N_DataTools_Strings">DataTools.Strings</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public static string SpaceOperators(
	string value,
	string Operators = "/\&^%*-+()[]{}",
	string SepChars = null,
	string StickyCharsLeft = "",
	string StickyCharsRight = "+-",
	string NoStickyChars = ""
)
```

**VB**<br />
``` VB
Public Shared Function SpaceOperators ( 
	value As String,
	Optional Operators As String = "/\&^%*-+()[]{}",
	Optional SepChars As String = Nothing,
	Optional StickyCharsLeft As String = "",
	Optional StickyCharsRight As String = "+-",
	Optional NoStickyChars As String = ""
) As String
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The text to process.</dd><dt>Operators (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The list of operator characters to use.</dd><dt>SepChars (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The list of separator characters to use (default is all white space characters in the current culture).</dd><dt>StickyCharsLeft (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Character operators that should stick to the text on their right if it is adjacent (not separated by a separator character).</dd><dt>StickyCharsRight (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Character operators that should stick to the text on their left if it is adjacent (not separated by a separator character).</dd><dt>NoStickyChars (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Characters that under no circumstances should stick to adjacent characters.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a><br />Processed text.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Strings_TextTools">TextTools Class</a><br /><a href="N_DataTools_Strings">DataTools.Strings Namespace</a><br />