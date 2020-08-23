# DiskDeviceInfo Class
 

An object that represents a physical disk, virtual disk, or volume on the system.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_DataTools_Interop_DeviceInfo">DataTools.Interop.DeviceInfo</a><br />&nbsp;&nbsp;&nbsp;&nbsp;DataTools.Interop.Disk.DiskDeviceInfo<br />
**Namespace:**&nbsp;<a href="N_DataTools_Interop_Disk">DataTools.Interop.Disk</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public class DiskDeviceInfo : DeviceInfo
```

**VB**<br />
``` VB
Public Class DiskDeviceInfo
	Inherits DeviceInfo
```

The DiskDeviceInfo type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Disk_DiskDeviceInfo__ctor">DiskDeviceInfo</a></td><td>
Initializes a new instance of the DiskDeviceInfo class</td></tr></table>&nbsp;
<a href="#diskdeviceinfo-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_DiskDeviceInfo_BackingStore">BackingStore</a></td><td>
Contains a list of VHD/VHDX files that make up a virtual hard drive.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_BusType">BusType</a></td><td>
Returns the type of bus that the device is hosted on.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_DiskDeviceInfo_Capabilities">Capabilities</a></td><td>
Physical device capabilities.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_Characteristics">Characteristics</a></td><td>
Retrieves any device characteristcs associated with the device.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_Children">Children</a></td><td>
Returns all child instance ids of this device.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_ClassDescription">ClassDescription</a></td><td>
Gets the device class description.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_ClassName">ClassName</a></td><td>
Gets the device class name.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_ContainerId">ContainerId</a></td><td>
Gets the hardware container Id.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_Description">Description</a></td><td>
Gets the description of the device.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_DeviceClass">DeviceClass</a></td><td>
Gets the device class type.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_DeviceClassDescription">DeviceClassDescription</a></td><td>
Returns a detailed description of the device class.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_DeviceClassGuid">DeviceClassGuid</a></td><td>
Gets the device class guid.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_DeviceClassIcon">DeviceClassIcon</a></td><td>
Gets the device class icon.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_DeviceIcon">DeviceIcon</a></td><td>
Retrieve a WPF BitmapSource image for use in binding.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_DeviceInterfaceClass">DeviceInterfaceClass</a></td><td>
Gets the device class type.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_DeviceInterfaceClassGuid">DeviceInterfaceClassGuid</a></td><td>
Gets the device interface class guid.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_DevicePath">DevicePath</a></td><td>
Get the physical device path that can be used by CreateFile
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_DiskDeviceInfo_DiskExtents">DiskExtents</a></td><td>
Partition locations on the physical disk or disks.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_DiskDeviceInfo_DiskLayout">DiskLayout</a></td><td>
Returns the disk layout and partition information on a physical disk where Type is not StorageType.Volume.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_DiskDeviceInfo_FileSystem">FileSystem</a></td><td>
The name of the file system for this volume.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_FriendlyName">FriendlyName</a></td><td>
Gets the friendly name for the device
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_HardwareIds">HardwareIds</a></td><td>
Gets all hardware Ids. Hardware Ids contain extractable data, including but not limited to device vendor id, device product id and USB HID page implementations.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_InstallDate">InstallDate</a></td><td>
Retrieves the install date for the device.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_InstanceId">InstanceId</a></td><td>
Gets the device instance id which is unique and can be passed to RunDLL property sheet functions and to match children with their parents.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_DiskDeviceInfo_IsVolume">IsVolume</a></td><td>
Indicates whether or not this structure refers to a volume or a device.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_DiskDeviceInfo_IsVolumeMounted">IsVolumeMounted</a></td><td>
Returns a value indicating whether this volume is mounted, if it represents a volume of a removeable drive.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_LinkedChildren">LinkedChildren</a></td><td>
Array of linked child DeviceInfo objects.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_LinkedParent">LinkedParent</a></td><td>
The linked parent DeviceInfo object.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_LocationInfo">LocationInfo</a></td><td>
Gets location information.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_LocationPaths">LocationPaths</a></td><td>
Gets all hardware location paths.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_Manufacturer">Manufacturer</a></td><td>
Gets the manufacturer.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_ModelId">ModelId</a></td><td>
Gets the Model Id.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_Parent">Parent</a></td><td>
Returns the parent instance id of this device.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_DiskDeviceInfo_PartitionInfo">PartitionInfo</a></td><td>
Returns partition information for a DiskDeviceInfo object whose Type = StorageType.Volume</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_DiskDeviceInfo_PartitionNumber">PartitionNumber</a></td><td>
If applicable, the partition number of the device.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_PDOName">PDOName</a></td><td>
Gets the PDO name. This value is used to match physical disk device instances with their respective interfaces.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_DiskDeviceInfo_PhysicalDevice">PhysicalDevice</a></td><td>
The physical disk drive number.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_PhysicalPath">PhysicalPath</a></td><td>
Gets the binary physical path.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_Pid">Pid</a></td><td>
Gets the product id raw number.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_ProductId">ProductId</a></td><td>
Gets the product Id string, which may or may not be a number. If it is a number, it is returned as a 4-character (WORD) hexadecimal string.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_RemovalPolicy">RemovalPolicy</a></td><td>
Specifies the removal policy of the device.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_SafeRemovalRequired">SafeRemovalRequired</a></td><td>
Specifies whether or not the device must be removed safely.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_DiskDeviceInfo_SectorSize">SectorSize</a></td><td>
The sector size of this volume, in bytes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_DiskDeviceInfo_SerialNumber">SerialNumber</a></td><td>
The volume serial number.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_DiskDeviceInfo_Size">Size</a></td><td>
Total capacity of storage device.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_DiskDeviceInfo_SizeFree">SizeFree</a></td><td>
Available capacity of volume.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_DiskDeviceInfo_SizeUsed">SizeUsed</a></td><td>
The total used space of the volume.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_DiskDeviceInfo_Type">Type</a></td><td>
TYpe of storage.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_UIDescription">UIDescription</a></td><td>
Returns a description of the device. The default is the value of ToString().
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_UINumber">UINumber</a></td><td>
Gets the UINumber
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_VendorId">VendorId</a></td><td>
Gets the vendor Id string, which may or may not be a number. If it is a number, it is returned as a 4-character (WORD) hexadecimal string.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_Vid">Vid</a></td><td>
Gets the vendor id raw number.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_DiskDeviceInfo_VirtualDisk">VirtualDisk</a></td><td>
Access the virtual disk object (if any).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_DiskDeviceInfo_VolumeFlags">VolumeFlags</a></td><td>
Volume flags and capabilities.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_DiskDeviceInfo_VolumeGuidPath">VolumeGuidPath</a></td><td>
The Volume GUID (parsing) path. This member can be used in a call to CreateFile for DeviceIoControl (for volumes).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_DiskDeviceInfo_VolumePaths">VolumePaths</a></td><td>
A list of all mount-points for the volume</td></tr></table>&nbsp;
<a href="#diskdeviceinfo-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_DeviceInfo_Equals">Equals</a></td><td>
Tests for device equality in a meaningful way. Every device has an instance id.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DataTools_Interop_DeviceInfo_ParseHw">ParseHw</a></td><td>
Parses the hardware Id.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_DeviceInfo_ShowDevicePropertiesDialog">ShowDevicePropertiesDialog</a></td><td>
Display the system device properties dialog page for this device.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Disk_DiskDeviceInfo_ToString">ToString</a></td><td>
Print friendly device information, including friendly name, mount points and the device's friendly size.
 (Overrides <a href="M_DataTools_Interop_DeviceInfo_ToString">DeviceInfo.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#diskdeviceinfo-class">Back to Top</a>

## Remarks


## See Also


#### Reference
<a href="N_DataTools_Interop_Disk">DataTools.Interop.Disk Namespace</a><br />