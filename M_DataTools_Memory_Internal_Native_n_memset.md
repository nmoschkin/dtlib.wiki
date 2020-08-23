# Native.n_memset Method 
 

Native Visual C Runtime memset.

**Namespace:**&nbsp;<a href="N_DataTools_Memory_Internal">DataTools.Memory.Internal</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
[DllImportAttribute("msvcrt.dll", EntryPoint = "memset", CallingConvention = CallingConvention.Cdecl)]
public static void n_memset(
	IntPtr dest,
	int c,
	IntPtr count
)
```

**VB**<br />
``` VB
<DllImportAttribute("msvcrt.dll", EntryPoint := "memset", CallingConvention := CallingConvention.Cdecl>]
Public Shared Sub n_memset ( 
	dest As IntPtr,
	c As Integer,
	count As IntPtr
)
```


#### Parameters
&nbsp;<dl><dt>dest</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />\[Missing <param name="dest"/> documentation for "M:DataTools.Memory.Internal.Native.n_memset(System.IntPtr,System.Int32,System.IntPtr)"\]</dd><dt>c</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />\[Missing <param name="c"/> documentation for "M:DataTools.Memory.Internal.Native.n_memset(System.IntPtr,System.Int32,System.IntPtr)"\]</dd><dt>count</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />\[Missing <param name="count"/> documentation for "M:DataTools.Memory.Internal.Native.n_memset(System.IntPtr,System.Int32,System.IntPtr)"\]</dd></dl>

## See Also


#### Reference
<a href="T_DataTools_Memory_Internal_Native">Native Class</a><br /><a href="N_DataTools_Memory_Internal">DataTools.Memory.Internal Namespace</a><br />