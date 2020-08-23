# Native.StrZeroF Delegate
 

IL Code: Scans for a null-terminated string starting at the specified pointer.

**Namespace:**&nbsp;<a href="N_DataTools_Memory_Internal">DataTools.Memory.Internal</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public delegate string StrZeroF(
	IntPtr p
)
```

**VB**<br />
``` VB
Public Delegate Function StrZeroF ( 
	p As IntPtr
) As String
```


#### Parameters
&nbsp;<dl><dt>p</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />Pointer in memory at which to begin scanning.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a><br />The zero-based character index of the null character.

## Remarks


## See Also


#### Reference
<a href="N_DataTools_Memory_Internal">DataTools.Memory.Internal Namespace</a><br />