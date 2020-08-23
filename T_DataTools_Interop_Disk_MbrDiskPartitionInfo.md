# MbrDiskPartitionInfo Class
 

Represents MBR style partition information.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_DataTools_Interop_Disk_DiskPartitionInfo">DataTools.Interop.Disk.DiskPartitionInfo</a><br />&nbsp;&nbsp;&nbsp;&nbsp;DataTools.Interop.Disk.MbrDiskPartitionInfo<br />
**Namespace:**&nbsp;<a href="N_DataTools_Interop_Disk">DataTools.Interop.Disk</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public class MbrDiskPartitionInfo : DiskPartitionInfo
```

**VB**<br />
``` VB
Public Class MbrDiskPartitionInfo
	Inherits DiskPartitionInfo
```

The MbrDiskPartitionInfo type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_MbrDiskPartitionInfo_Bootable">Bootable</a></td><td>
Indicates that the partition is bootable.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_MbrDiskPartitionInfo_HiddenSectors">HiddenSectors</a></td><td>
Total number of hidden sectors on this partition.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_DiskPartitionInfo_Offset">Offset</a></td><td>
Returns the starting offset, in bytes, of the partition relative to the beginning of the disk.
 (Inherited from <a href="T_DataTools_Interop_Disk_DiskPartitionInfo">DiskPartitionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_DiskPartitionInfo_PartitionNumber">PartitionNumber</a></td><td>
Returns the logical partition number of the partition on the disk.
 (Inherited from <a href="T_DataTools_Interop_Disk_DiskPartitionInfo">DiskPartitionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_DiskPartitionInfo_PartitionStyle">PartitionStyle</a></td><td>
Returns the style of the partition (MBR or GPT).
 (Inherited from <a href="T_DataTools_Interop_Disk_DiskPartitionInfo">DiskPartitionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_MbrDiskPartitionInfo_PartitionType">PartitionType</a></td><td>
Return the MBR partition type byte code.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_MbrDiskPartitionInfo_PartitionTypeInfo">PartitionTypeInfo</a></td><td>
Return detailed information about the partition type.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_MbrDiskPartitionInfo_Recognized">Recognized</a></td><td>
The partition is a recognized partition type by the operating system.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_DiskPartitionInfo_Size">Size</a></td><td>
Returns the size, in bytes, of the partition.
 (Inherited from <a href="T_DataTools_Interop_Disk_DiskPartitionInfo">DiskPartitionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_DiskPartitionInfo_TypeName">TypeName</a></td><td>
Returns the friendly type name of the partition type.
 (Inherited from <a href="T_DataTools_Interop_Disk_DiskPartitionInfo">DiskPartitionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_MbrDiskPartitionInfo_TypeString">TypeString</a></td><td>
Represents a type identifier byte code.
 (Overrides DiskPartitionInfo.TypeString.)</td></tr></table>&nbsp;
<a href="#mbrdiskpartitioninfo-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#mbrdiskpartitioninfo-class">Back to Top</a>

## Remarks


## See Also


#### Reference
<a href="N_DataTools_Interop_Disk">DataTools.Interop.Disk Namespace</a><br />