# SafePtr.FromStructAt(*T*) Method 
 

Sets the contents of a structure into a memory buffer at the specified byte index.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public virtual void FromStructAt<T>(
	IntPtr byteIndex,
	T val
)
where T : struct, new()

```

**VB**<br />
``` VB
Public Overridable Sub FromStructAt(Of T As {Structure, New}) ( 
	byteIndex As IntPtr,
	val As T
)
```


#### Parameters
&nbsp;<dl><dt>byteIndex</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />The byte index relative to the pointer at which to begin copying.</dd><dt>val</dt><dd>Type: *T*<br />The structure to set.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of structure to set.</dd></dl>

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Memory_SafePtr">SafePtr Class</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />