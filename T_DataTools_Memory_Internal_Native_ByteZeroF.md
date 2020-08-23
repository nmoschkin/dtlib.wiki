# Native.ByteZeroF Delegate
 

IL Code: Scans for a null byte starting at the specified pointer.

**Namespace:**&nbsp;<a href="N_DataTools_Memory_Internal">DataTools.Memory.Internal</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public delegate int ByteZeroF(
	IntPtr p
)
```

**VB**<br />
``` VB
Public Delegate Function ByteZeroF ( 
	p As IntPtr
) As Integer
```


#### Parameters
&nbsp;<dl><dt>p</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />Pointer in memory at which to begin scanning.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">Int32</a><br />The zero-based byte index of the null byte.

## Remarks


## See Also


#### Reference
<a href="N_DataTools_Memory_Internal">DataTools.Memory.Internal Namespace</a><br />