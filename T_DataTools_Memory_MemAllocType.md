# MemAllocType Enumeration
 

Specifies the type of memory allocated for the given blob.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum MemAllocType
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration MemAllocType
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Memory.MemAllocType.Invalid">**Invalid**</td><td>0</td><td>Invalid memory.</td></tr><tr><td /><td target="F:DataTools.Memory.MemAllocType.Heap">**Heap**</td><td>1</td><td>Normal heap memory.</td></tr><tr><td /><td target="F:DataTools.Memory.MemAllocType.Network">**Network**</td><td>2</td><td>NetApi memory.</td></tr><tr><td /><td target="F:DataTools.Memory.MemAllocType.Virtual">**Virtual**</td><td>4</td><td>Virtual memory.</td></tr><tr><td /><td target="F:DataTools.Memory.MemAllocType.Com">**Com**</td><td>8</td><td>COM memory.</td></tr><tr><td /><td target="F:DataTools.Memory.MemAllocType.Aligned">**Aligned**</td><td>32</td><td>The memory is aligned.</td></tr><tr><td /><td target="F:DataTools.Memory.MemAllocType.Other">**Other**</td><td>64</td><td>Other/Unknown (or unowned) memory.</td></tr></table>

## Remarks


## See Also


#### Reference
<a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />