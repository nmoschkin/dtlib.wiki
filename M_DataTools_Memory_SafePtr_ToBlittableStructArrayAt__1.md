# SafePtr.ToBlittableStructArrayAt(*T*) Method 
 

Copies the contents of the buffer at the specified index into a blittable structure array.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public virtual T[] ToBlittableStructArrayAt<T>(
	IntPtr byteIndex
)
where T : struct, new()

```

**VB**<br />
``` VB
Public Overridable Function ToBlittableStructArrayAt(Of T As {Structure, New}) ( 
	byteIndex As IntPtr
) As T()
```


#### Parameters
&nbsp;<dl><dt>byteIndex</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />The index at which to begin copying.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The structure type.</dd></dl>

#### Return Value
Type: *T*[]<br />An array of T.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Memory_SafePtr">SafePtr Class</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />