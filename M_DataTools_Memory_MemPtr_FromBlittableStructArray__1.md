# MemPtr.FromBlittableStructArray(*T*) Method 
 

Copies a blittable structure array into the buffer, initializing a new buffer, if necessary.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public void FromBlittableStructArray<T>(
	T[] value
)
where T : struct, new()

```

**VB**<br />
``` VB
Public Sub FromBlittableStructArray(Of T As {Structure, New}) ( 
	value As T()
)
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: *T*[]<br />The structure array to copy.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The structure type.</dd></dl>

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Memory_MemPtr">MemPtr Structure</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />