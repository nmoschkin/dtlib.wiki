# PartitionBootability Enumeration
 

Partition bootability flags

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Disk">DataTools.Interop.Disk</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum PartitionBootability
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration PartitionBootability
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Interop.Disk.PartitionBootability.NoInfo">**NoInfo**</td><td>0</td><td>No information.</td></tr><tr><td /><td target="F:DataTools.Interop.Disk.PartitionBootability.No">**No**</td><td>1</td><td>Generally not bootable.</td></tr><tr><td /><td target="F:DataTools.Interop.Disk.PartitionBootability.Yes">**Yes**</td><td>2</td><td>Generally bootable.</td></tr><tr><td /><td target="F:DataTools.Interop.Disk.PartitionBootability.x86">**x86**</td><td>4</td><td>Bootable on x86 systems.</td></tr><tr><td /><td target="F:DataTools.Interop.Disk.PartitionBootability.I286">**I286**</td><td>8</td><td>Bootable on 286 or greater systems.</td></tr><tr><td /><td target="F:DataTools.Interop.Disk.PartitionBootability.I386">**I386**</td><td>16</td><td>Bootable on 386 or greater systems.</td></tr><tr><td /><td target="F:DataTools.Interop.Disk.PartitionBootability.I486">**I486**</td><td>32</td><td>Bootable on 486 or greater systems.</td></tr><tr><td /><td target="F:DataTools.Interop.Disk.PartitionBootability.I586">**I586**</td><td>64</td><td>Bootable on 586/Pentium or greater systems.</td></tr><tr><td /><td target="F:DataTools.Interop.Disk.PartitionBootability.M68000">**M68000**</td><td>256</td><td>Bootable on Motorola 68000 systems.</td></tr><tr><td /><td target="F:DataTools.Interop.Disk.PartitionBootability.I8080Z80">**I8080Z80**</td><td>512</td><td>Bootable on Intel 8080 / Zilog Z80 systems.</td></tr><tr><td /><td target="F:DataTools.Interop.Disk.PartitionBootability.AAP">**AAP**</td><td>1024</td><td>Bootable as an Adavanced Active Partition.</td></tr><tr><td /><td target="F:DataTools.Interop.Disk.PartitionBootability.PowerPC">**PowerPC**</td><td>2048</td><td>Bootable on PowerPC systems.</td></tr></table>

## Remarks


## See Also


#### Reference
<a href="N_DataTools_Interop_Disk">DataTools.Interop.Disk Namespace</a><br />