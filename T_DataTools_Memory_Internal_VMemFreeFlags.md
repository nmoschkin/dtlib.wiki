# VMemFreeFlags Enumeration
 

\[Missing <summary> documentation for "T:DataTools.Memory.Internal.VMemFreeFlags"\]

**Namespace:**&nbsp;<a href="N_DataTools_Memory_Internal">DataTools.Memory.Internal</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum VMemFreeFlags
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration VMemFreeFlags
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Memory.Internal.VMemFreeFlags.MEM_DECOMMIT">**MEM_DECOMMIT**</td><td>16384</td><td>Decommits the specified region of committed pages. After the operation, the pages are in the reserved state. The function does not fail if you attempt to decommit an uncommitted page. This means that you can decommit a range of pages without first determining the current commitment state. Do not use this value with MEM_RELEASE.</td></tr><tr><td /><td target="F:DataTools.Memory.Internal.VMemFreeFlags.MEM_RELEASE">**MEM_RELEASE**</td><td>32768</td><td>Releases the specified region of pages. After this operation, the pages are in the free state.</td></tr></table>

## See Also


#### Reference
<a href="N_DataTools_Memory_Internal">DataTools.Memory.Internal Namespace</a><br />