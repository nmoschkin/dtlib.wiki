# SafePtr.FromBlittableStructArray(*T*) Method 
 

Copies a blittable structure array into the buffer, initializing a new buffer, if necessary.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public virtual void FromBlittableStructArray<T>(
	T[] value
)
where T : struct, new()

```

**VB**<br />
``` VB
Public Overridable Sub FromBlittableStructArray(Of T As {Structure, New}) ( 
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
<a href="T_DataTools_Memory_SafePtr">SafePtr Class</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />