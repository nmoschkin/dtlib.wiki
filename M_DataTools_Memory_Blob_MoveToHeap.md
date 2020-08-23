# Blob.MoveToHeap Method 
 

Moves the specified blob to the specified heap, copying and freeing memory, if necessary.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public static bool MoveToHeap(
	Blob bl,
	BlobHeap heap
)
```

**VB**<br />
``` VB
Public Shared Function MoveToHeap ( 
	bl As Blob,
	heap As BlobHeap
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>bl</dt><dd>Type: <a href="T_DataTools_Memory_Blob">DataTools.Memory.Blob</a><br />The blob</dd><dt>heap</dt><dd>Type: <a href="T_DataTools_Memory_BlobHeap">DataTools.Memory.BlobHeap</a><br />The heap</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">Boolean</a><br />True if successful.

## See Also


#### Reference
<a href="T_DataTools_Memory_Blob">Blob Class</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />