# DataTools.Interop.Disk Namespace

## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_DataTools_Interop_Disk_DiskDeviceInfo">DiskDeviceInfo</a></td><td>
An object that represents a disk or volume device on the system.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_DataTools_Interop_Disk_DiskLayoutInfo">DiskLayoutInfo</a></td><td>
Base class for disk device layout information.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_DataTools_Interop_Disk_DiskPartitionInfo">DiskPartitionInfo</a></td><td>
Base class for disk partition information.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_DataTools_Interop_Disk_FileNotifyInfo">FileNotifyInfo</a></td><td>
Class that provides information about an event that has occurred on a watch file system item.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_DataTools_Interop_Disk_FSMonitor">FSMonitor</a></td><td>
Class to watch the file system.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_DataTools_Interop_Disk_FSMonitorEventArgs">FSMonitorEventArgs</a></td><td>
Class that specifies details and arguments for an FSMonitor event.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_DataTools_Interop_Disk_GptCodeInfo">GptCodeInfo</a></td><td>
Contains the master list of all known Gpt partition types as GptCodeInfo objects.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_DataTools_Interop_Disk_GptDiskLayoutInfo">GptDiskLayoutInfo</a></td><td>
Represents Gpt style disk layout information.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_DataTools_Interop_Disk_GptDiskPartitionInfo">GptDiskPartitionInfo</a></td><td>
Represents GPT style partition information.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_DataTools_Interop_Disk_MbrDiskLayoutInfo">MbrDiskLayoutInfo</a></td><td>
Represents Mbr-style disk layout information.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_DataTools_Interop_Disk_MbrDiskPartitionInfo">MbrDiskPartitionInfo</a></td><td>
Represents MBR style partition information.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_DataTools_Interop_Disk_MonitorClosedEventArgs">MonitorClosedEventArgs</a></td><td>
Class to describe a MonitorClosed event.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_DataTools_Interop_Disk_PartitionCodeInfo">PartitionCodeInfo</a></td><td>
Contains the master list of all known partition types as PartitionCodeInfo objects.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_DataTools_Interop_Disk_VirtualDisk">VirtualDisk</a></td><td>
Encapsulates a virtual disk device (iso, vhd, or vhdx).</td></tr></table>

## Structures
&nbsp;<table><tr><th></th><th>Structure</th><th>Description</th></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_DataTools_Interop_Disk_FILE_NOTIFY_INFORMATION">FILE_NOTIFY_INFORMATION</a></td><td>
File notification structure (pointer structure).</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_DataTools_Interop_Disk_FriendlyPartitionId">FriendlyPartitionId</a></td><td>
Prints a friendly hexadecimal Mbr partition byte code.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_DataTools_Interop_Disk_IDiskLayout">IDiskLayout</a></td><td>
Represents the partition configuration for an entire disk device.</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_DataTools_Interop_Disk_IDiskPartition">IDiskPartition</a></td><td>
Represents a partition on a disk device.</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_DataTools_Interop_Disk_IGuid">IGuid</a></td><td>
Represents something that is identifiable by its GUID.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_DataTools_Interop_Disk_FileActions">FileActions</a></td><td>
Specifies an action on a file or a folder.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_DataTools_Interop_Disk_GptPartitionAttributes">GptPartitionAttributes</a></td><td>
Gpt Partition Flags</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_DataTools_Interop_Disk_MonitorClosedState">MonitorClosedState</a></td><td>
Reasons for monitor closure.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_DataTools_Interop_Disk_NotifyFilter">NotifyFilter</a></td><td>
Sets the filter criteria for directory change notifications.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_DataTools_Interop_Disk_PartitionAccess">PartitionAccess</a></td><td>
Partition access feature flags.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_DataTools_Interop_Disk_PartitionBootability">PartitionBootability</a></td><td>
Partition bootability flags</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_DataTools_Interop_Disk_PartitionCharacteristics">PartitionCharacteristics</a></td><td>
Partition characteristics.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_DataTools_Interop_Disk_PartitionOccurrence">PartitionOccurrence</a></td><td>
Partition occurrence flags (where on the disk a partition entry may occur).</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_DataTools_Interop_Disk_PartitionStyle">PartitionStyle</a></td><td>
Partition styles.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_DataTools_Interop_Disk_VirtualStorageType">VirtualStorageType</a></td><td>
Virtual storage type.</td></tr></table>&nbsp;
