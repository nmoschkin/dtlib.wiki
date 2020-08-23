# Strings.MBString Method 
 

Prints a number as a string of the given base.

**Namespace:**&nbsp;<a href="N_DataTools_Strings">DataTools.Strings</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public static string MBString(
	Object value,
	int Base = 10,
	PadTypes PadType = PadTypes.Auto,
	string workChars = null
)
```

**VB**<br />
``` VB
Public Shared Function MBString ( 
	value As Object,
	Optional Base As Integer = 10,
	Optional PadType As PadTypes = PadTypes.Auto,
	Optional workChars As String = Nothing
) As String
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />The value to print (must be an integer type of 8, 16, 32 or 64 bits; floating point values are not allowed).</dd><dt>Base (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />Specifies the numeric base used to calculated the printed characters.</dd><dt>PadType (Optional)</dt><dd>Type: PadTypes<br />Specifies the type of padding to use.</dd><dt>workChars (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Specifies an alternate set of glyphs to use for printing.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a><br />A character string representing the input value as printed text in the desired base.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Strings_Strings">Strings Class</a><br /><a href="N_DataTools_Strings">DataTools.Strings Namespace</a><br />