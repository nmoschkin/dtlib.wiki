# SafePtr.FromStruct(*T*) Method 
 

Sets the contents of a structure into an unmanaged pointer.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public virtual void FromStruct<T>(
	T val
)
where T : struct, new()

```

**VB**<br />
``` VB
Public Overridable Sub FromStruct(Of T As {Structure, New}) ( 
	val As T
)
```


#### Parameters
&nbsp;<dl><dt>val</dt><dd>Type: *T*<br />The structure to set.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of structure to set.</dd></dl>

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Memory_SafePtr">SafePtr Class</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />