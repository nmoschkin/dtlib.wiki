# GptPartitionAttributes Enumeration
 

Gpt Partition Flags

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Disk">DataTools.Interop.Disk</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum GptPartitionAttributes
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration GptPartitionAttributes
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Interop.Disk.GptPartitionAttributes.RequiredPartition">**RequiredPartition**</td><td>1</td><td>The partition is required for the platform.</td></tr><tr><td /><td target="F:DataTools.Interop.Disk.GptPartitionAttributes.NoBlockIoProtocol">**NoBlockIoProtocol**</td><td>2</td><td>UEFI does not produce a block IO device for this partition.</td></tr><tr><td /><td target="F:DataTools.Interop.Disk.GptPartitionAttributes.LegacyBiosBootable">**LegacyBiosBootable**</td><td>4</td><td>The partition is visible as bootable to legacy software.</td></tr><tr><td /><td target="F:DataTools.Interop.Disk.GptPartitionAttributes.UefiReservedMask">**UefiReservedMask**</td><td>281474976710648</td><td>UEFI reserved bits 3-47.</td></tr><tr><td /><td target="F:DataTools.Interop.Disk.GptPartitionAttributes.PlatformReservedMask">**PlatformReservedMask**</td><td>18446462598732840960</td><td>Platform reserved bits 48-63.</td></tr></table>

## Remarks


## See Also


#### Reference
<a href="N_DataTools_Interop_Disk">DataTools.Interop.Disk Namespace</a><br />