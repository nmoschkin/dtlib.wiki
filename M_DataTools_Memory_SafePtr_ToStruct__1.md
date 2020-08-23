# SafePtr.ToStruct(*T*) Method 
 

Converts the contents of an unmanaged pointer into a structure.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public virtual T ToStruct<T>()
where T : struct, new()

```

**VB**<br />
``` VB
Public Overridable Function ToStruct(Of T As {Structure, New}) As T
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of structure requested.</dd></dl>

#### Return Value
Type: *T*<br />New instance of T.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Memory_SafePtr">SafePtr Class</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />