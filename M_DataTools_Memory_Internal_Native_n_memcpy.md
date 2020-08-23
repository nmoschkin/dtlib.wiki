# Native.n_memcpy Method 
 

Native Visual C Runtime memcpy.

**Namespace:**&nbsp;<a href="N_DataTools_Memory_Internal">DataTools.Memory.Internal</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
[DllImportAttribute("msvcrt.dll", EntryPoint = "memcpy", CallingConvention = CallingConvention.Cdecl)]
public static IntPtr n_memcpy(
	IntPtr dest,
	IntPtr src,
	UIntPtr count
)
```

**VB**<br />
``` VB
<DllImportAttribute("msvcrt.dll", EntryPoint := "memcpy", CallingConvention := CallingConvention.Cdecl>]
Public Shared Function n_memcpy ( 
	dest As IntPtr,
	src As IntPtr,
	count As UIntPtr
) As IntPtr
```


#### Parameters
&nbsp;<dl><dt>dest</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />\[Missing <param name="dest"/> documentation for "M:DataTools.Memory.Internal.Native.n_memcpy(System.IntPtr,System.IntPtr,System.UIntPtr)"\]</dd><dt>src</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />\[Missing <param name="src"/> documentation for "M:DataTools.Memory.Internal.Native.n_memcpy(System.IntPtr,System.IntPtr,System.UIntPtr)"\]</dd><dt>count</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.uintptr" target="_blank">System.UIntPtr</a><br />\[Missing <param name="count"/> documentation for "M:DataTools.Memory.Internal.Native.n_memcpy(System.IntPtr,System.IntPtr,System.UIntPtr)"\]</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">IntPtr</a>

## See Also


#### Reference
<a href="T_DataTools_Memory_Internal_Native">Native Class</a><br /><a href="N_DataTools_Memory_Internal">DataTools.Memory.Internal Namespace</a><br />