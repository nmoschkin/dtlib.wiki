# TextTools.TightenText Method 
 

Tightens up a text string by removing extra "stuff" for parsing (possibly in a lexer).

**Namespace:**&nbsp;<a href="N_DataTools_Strings">DataTools.Strings</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public static string TightenText(
	string Input,
	bool RemoveOperatorGaps = true,
	bool RemoveComments = true,
	string CommentChars = "'"
)
```

**VB**<br />
``` VB
Public Shared Function TightenText ( 
	Input As String,
	Optional RemoveOperatorGaps As Boolean = true,
	Optional RemoveComments As Boolean = true,
	Optional CommentChars As String = "'"
) As String
```


#### Parameters
&nbsp;<dl><dt>Input</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The input to process.</dd><dt>RemoveOperatorGaps (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Specify whether to remove the gaps between equals signs and values.</dd><dt>RemoveComments (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Specifies whether to remove comments.</dd><dt>CommentChars (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Comment characters to use to discern comments.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a><br />Processed text.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Strings_TextTools">TextTools Class</a><br /><a href="N_DataTools_Strings">DataTools.Strings Namespace</a><br />