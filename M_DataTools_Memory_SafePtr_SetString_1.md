# SafePtr.SetString Method (IntPtr, String, Encoding)
 

Sets the memory at the specified byte index to the specified string using the optional specified encoding. A null termination character is appended to the string before the encoding conversion.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public void SetString(
	IntPtr byteIndex,
	string s,
	Encoding enc
)
```

**VB**<br />
``` VB
Public Sub SetString ( 
	byteIndex As IntPtr,
	s As String,
	enc As Encoding
)
```


#### Parameters
&nbsp;<dl><dt>byteIndex</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />\[Missing <param name="byteIndex"/> documentation for "M:DataTools.Memory.SafePtr.SetString(System.IntPtr,System.String,System.Text.Encoding)"\]</dd><dt>s</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />\[Missing <param name="s"/> documentation for "M:DataTools.Memory.SafePtr.SetString(System.IntPtr,System.String,System.Text.Encoding)"\]</dd><dt>enc</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.text.encoding" target="_blank">System.Text.Encoding</a><br />Optional System.Text.Encoding object (default is Windows Unicode = UTF16LE / wchar_t).</dd></dl>

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Memory_SafePtr">SafePtr Class</a><br /><a href="Overload_DataTools_Memory_SafePtr_SetString">SetString Overload</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />