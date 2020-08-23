# Strings.MBValue Method 
 

Returns a number from a string of the given base.

**Namespace:**&nbsp;<a href="N_DataTools_Strings">DataTools.Strings</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public static ulong MBValue(
	string ValueString,
	int Base = 10,
	string workChars = null
)
```

**VB**<br />
``` VB
Public Shared Function MBValue ( 
	ValueString As String,
	Optional Base As Integer = 10,
	Optional workChars As String = Nothing
) As ULong
```


#### Parameters
&nbsp;<dl><dt>ValueString</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The numeric value string to parse.</dd><dt>Base (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />The base to use in order to parse the string.</dd><dt>workChars (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Specifies an alternate set of glyphs to use for translation.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.uint64" target="_blank">UInt64</a><br />A 64 bit unsigned number.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Strings_Strings">Strings Class</a><br /><a href="N_DataTools_Strings">DataTools.Strings Namespace</a><br />