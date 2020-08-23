# MemPtr.ToBlittableStructArray(*T*) Method 
 

Copies the contents of the buffer into a blittable structure array.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public T[] ToBlittableStructArray<T>()
where T : struct, new()

```

**VB**<br />
``` VB
Public Function ToBlittableStructArray(Of T As {Structure, New}) As T()
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The structure type.</dd></dl>

#### Return Value
Type: *T*[]<br />An array of T.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Memory_MemPtr">MemPtr Structure</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />