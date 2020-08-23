# MemoryStates Enumeration
 

\[Missing <summary> documentation for "T:DataTools.Memory.Internal.MemoryStates"\]

**Namespace:**&nbsp;<a href="N_DataTools_Memory_Internal">DataTools.Memory.Internal</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum MemoryStates
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration MemoryStates
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Memory.Internal.MemoryStates.MEM_COMMIT">**MEM_COMMIT**</td><td>4096</td><td>Indicates committed pages for which physical storage has been allocated, either in memory or in the paging file on disk.</td></tr><tr><td /><td target="F:DataTools.Memory.Internal.MemoryStates.MEM_FREE">**MEM_FREE**</td><td>65536</td><td>Indicates free pages not accessible to the calling process and available to be allocated. For free pages, the information in the AllocationBase, AllocationProtect, Protect, and Type members is undefined.</td></tr><tr><td /><td target="F:DataTools.Memory.Internal.MemoryStates.MEM_RESERVE">**MEM_RESERVE**</td><td>8192</td><td>Indicates reserved pages where a range of the process's virtual address space is reserved without any physical storage</td></tr></table>

## See Also


#### Reference
<a href="N_DataTools_Memory_Internal">DataTools.Memory.Internal Namespace</a><br />