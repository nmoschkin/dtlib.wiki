# TextTools.JustNumbers Method 
 

Returns a string suitable for parsing by Val() or <a href="M_DataTools_Strings_TextTools_FVal">FVal(String)</a>. The default behavior processes the string exactly as the Val function looks at it, but it is customizable.

**Namespace:**&nbsp;<a href="N_DataTools_Strings">DataTools.Strings</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public static string JustNumbers(
	string value,
	bool justFirst = true,
	bool allInOne = true,
	int maxSkip = 0,
	string skipChars = "$£€#"",
	ref string[] values = null,
	char decimalChar = '.'
)
```

**VB**<br />
``` VB
Public Shared Function JustNumbers ( 
	value As String,
	Optional justFirst As Boolean = true,
	Optional allInOne As Boolean = true,
	Optional maxSkip As Integer = 0,
	Optional skipChars As String = "$£€#"",
	Optional ByRef values As String() = Nothing,
	Optional decimalChar As Char = "."C
) As String
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />String to process.</dd><dt>justFirst (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Whether to process just the first discovered word.</dd><dt>allInOne (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Whether to merge all word blocks together before processing.</dd><dt>maxSkip (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />The maximum number of words to skip in search of a number.</dd><dt>skipChars (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Specific characters to ignore or step over in search of a number (default is common currency).</dd><dt>values (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a>[]<br />Receives the string values of all discovered individual numbers based upon the selected configuration.</dd><dt>decimalChar (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank">System.Char</a><br />\[Missing <param name="decimalChar"/> documentation for "M:DataTools.Strings.TextTools.JustNumbers(System.String,System.Boolean,System.Boolean,System.Int32,System.String,System.String[]@,System.Char)"\]</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a><br />A result ready to be parsed by a numeric parser.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Strings_TextTools">TextTools Class</a><br /><a href="N_DataTools_Strings">DataTools.Strings Namespace</a><br />