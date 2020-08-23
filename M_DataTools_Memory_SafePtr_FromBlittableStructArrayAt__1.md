# SafePtr.FromBlittableStructArrayAt(*T*) Method 
 

Copies a blittable structure array into the buffer at the specified index, initializing a new buffer, if necessary.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public virtual void FromBlittableStructArrayAt<T>(
	IntPtr byteIndex,
	T[] value
)
where T : struct, new()

```

**VB**<br />
``` VB
Public Overridable Sub FromBlittableStructArrayAt(Of T As {Structure, New}) ( 
	byteIndex As IntPtr,
	value As T()
)
```


#### Parameters
&nbsp;<dl><dt>byteIndex</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />The index at which to begin copying.</dd><dt>value</dt><dd>Type: *T*[]<br />The structure array to copy.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The structure type.</dd></dl>

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Memory_SafePtr">SafePtr Class</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />