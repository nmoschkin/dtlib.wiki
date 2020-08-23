# VMemAllocFlags Enumeration
 

\[Missing <summary> documentation for "T:DataTools.Memory.Internal.VMemAllocFlags"\]

**Namespace:**&nbsp;<a href="N_DataTools_Memory_Internal">DataTools.Memory.Internal</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum VMemAllocFlags
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration VMemAllocFlags
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Memory.Internal.VMemAllocFlags.MEM_COMMIT">**MEM_COMMIT**</td><td>4096</td><td>Allocates memory charges (from the overall size of memory and the paging files on disk) for the specified reserved memory pages. The function also guarantees that when the caller later initially accesses the memory, the contents will be zero. Actual physical pages are not allocated unless/until the virtual addresses are actually accessed.</td></tr><tr><td /><td target="F:DataTools.Memory.Internal.VMemAllocFlags.MEM_RESERVE">**MEM_RESERVE**</td><td>8192</td><td>Reserves a range of the process's virtual address space without allocating any actual physical storage in memory or in the paging file on disk.</td></tr><tr><td /><td target="F:DataTools.Memory.Internal.VMemAllocFlags.MEM_RESET">**MEM_RESET**</td><td>524288</td><td>Indicates that data in the memory range specified by lpAddress and dwSize is no longer of interest. The pages should not be read from or written to the paging file. However, the memory block will be used again later, so it should not be decommitted. This value cannot be used with any other value.</td></tr><tr><td /><td target="F:DataTools.Memory.Internal.VMemAllocFlags.MEM_RESET_UNDO">**MEM_RESET_UNDO**</td><td>16777216</td><td>MEM_RESET_UNDO should only be called on an address range to which MEM_RESET was successfully applied earlier. It indicates that the data in the specified memory range specified by lpAddress and dwSize is of interest to the caller and attempts to reverse the effects of MEM_RESET. If the function succeeds, that means all data in the specified address range is intact. If the function fails, at least some of the data in the address range has been replaced with zeroes.</td></tr><tr><td /><td target="F:DataTools.Memory.Internal.VMemAllocFlags.MEM_LARGE_PAGES">**MEM_LARGE_PAGES**</td><td>536870912</td><td>Allocates memory using large page support. The size and alignment must be a multiple of the large-page minimum. To obtain this value, use the GetLargePageMinimum function.</td></tr><tr><td /><td target="F:DataTools.Memory.Internal.VMemAllocFlags.MEM_PHYSICAL">**MEM_PHYSICAL**</td><td>4194304</td><td>Reserves an address range that can be used to map Address Windowing Extensions (AWE) pages. This value must be used with MEM_RESERVE and no other values.</td></tr><tr><td /><td target="F:DataTools.Memory.Internal.VMemAllocFlags.MEM_TOP_DOWN">**MEM_TOP_DOWN**</td><td>1048576</td><td>Allocates memory at the highest possible address. This can be slower than regular allocations, especially when there are many allocations.</td></tr><tr><td /><td target="F:DataTools.Memory.Internal.VMemAllocFlags.MEM_WRITE_WATCH">**MEM_WRITE_WATCH**</td><td>2097152</td><td>Causes the system to track pages that are written to in the allocated region. If you specify this value, you must also specify MEM_RESERVE.</td></tr></table>

## See Also


#### Reference
<a href="N_DataTools_Memory_Internal">DataTools.Memory.Internal Namespace</a><br />