# MemPtr.Pin Method 
 

Pin an object, associate the MemPtr with the address of the pinned object and return the GCHandle.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public GCHandle Pin(
	Object obj
)
```

**VB**<br />
``` VB
Public Function Pin ( 
	obj As Object
) As GCHandle
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />Object to pin and associate.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.gchandle" target="_blank">GCHandle</a><br />A GCHandle to the pinned object.

## Remarks
MemPtr must be empty for this function to succeed.

## See Also


#### Reference
<a href="T_DataTools_Memory_MemPtr">MemPtr Structure</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />