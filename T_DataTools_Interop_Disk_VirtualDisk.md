# VirtualDisk Class
 

Encapsulates a virtual disk device (iso, vhd, or vhdx).


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />&nbsp;&nbsp;DataTools.Interop.Disk.VirtualDisk<br />
**Namespace:**&nbsp;<a href="N_DataTools_Interop_Disk">DataTools.Interop.Disk</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public class VirtualDisk
```

**VB**<br />
``` VB
Public Class VirtualDisk
```

The VirtualDisk type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Disk_VirtualDisk__ctor_1">VirtualDisk(String)</a></td><td>
Initialize the virtual disk object with an existing virtual disk.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Disk_VirtualDisk__ctor_2">VirtualDisk(String, Boolean)</a></td><td>
Initialize the virtual disk object with an existing virtual disk, and optionally open the disk.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Disk_VirtualDisk__ctor">VirtualDisk(DiskDeviceInfo, Boolean)</a></td><td>
Initializes a new instance of a virtual drive with the specified DiskDeviceInfo object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Disk_VirtualDisk__ctor_3">VirtualDisk(String, Boolean, Boolean)</a></td><td>
Initialize the virtual disk object with an existing virtual disk, and optionally open the disk.</td></tr></table>&nbsp;
<a href="#virtualdisk-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_VirtualDisk_Attached">Attached</a></td><td>
Indicates whether the virtual drive is attached.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_VirtualDisk_BackingStore">BackingStore</a></td><td>
Returns the backing store paths.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_VirtualDisk_Capabilities">Capabilities</a></td><td>
Returns the DeviceCapabilities enumeration.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_VirtualDisk_DevicePath">DevicePath</a></td><td>
Returns the device path.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_VirtualDisk_DeviceType">DeviceType</a></td><td>
Returns the device type.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_VirtualDisk_FriendlyName">FriendlyName</a></td><td>
Returns the device friendly name.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_VirtualDisk_Handle">Handle</a></td><td>
Returns the handle to the open virtual disk.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_VirtualDisk_Identifier">Identifier</a></td><td>
Returns the unique Guid identifier of the virtual drive.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_VirtualDisk_ImageFile">ImageFile</a></td><td>
Gets or sets the VHD/VHDX/ISO image file for the current object. If set, any current image is closed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_VirtualDisk_InstanceId">InstanceId</a></td><td>
Returns the hardware instance id.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_VirtualDisk_IsOpen">IsOpen</a></td><td>
Indicates whether the virtual drive is open.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_VirtualDisk_PhysicalDevice">PhysicalDevice</a></td><td>
Returns the PhysicalDriveX number.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_VirtualDisk_PhysicalPath">PhysicalPath</a></td><td>
Returns the physical hardware path of the device.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_VirtualDisk_PhysicalSize">PhysicalSize</a></td><td>
Returns the actual physical size of the the virtual drive, as stored on the primary media.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_VirtualDisk_Size">Size</a></td><td>
Returns the virtual size of the drive.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_VirtualDisk_Type">Type</a></td><td>
Returns the storage device type.</td></tr></table>&nbsp;
<a href="#virtualdisk-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Disk_VirtualDisk_Attach">Attach()</a></td><td>
Mount the virtual drive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Disk_VirtualDisk_Attach_1">Attach(Boolean)</a></td><td>
Mount the virtual drive, permanently. The virtual drive will stay mounted beyond the lifetime of this instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Disk_VirtualDisk_Close">Close</a></td><td>
Close the disk instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Disk_VirtualDisk_Create">Create</a></td><td>
Creates a new virtual disk device file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Disk_VirtualDisk_Detach">Detach</a></td><td>
Dismount the drive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Disk_VirtualDisk_Dispose">Dispose()</a></td><td>
Releases all resources used by the VirtualDisk</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DataTools_Interop_Disk_VirtualDisk_Dispose_1">Dispose(Boolean)</a></td><td>
Dispose of the current instance and close all handles.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Disk_VirtualDisk_Equals">Equals</a></td><td>
Tests the string object for equality.
 (Overrides <a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Disk_VirtualDisk_Open">Open()</a></td><td>
Open the virtual disk.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Disk_VirtualDisk_Open_1">Open(Boolean)</a></td><td>
Open the virtual disk.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Disk_VirtualDisk_Open_2">Open(String)</a></td><td>
Open the specified virtual disk image file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Disk_VirtualDisk_Open_3">Open(String, Boolean)</a></td><td>
Open the specified disk image file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Disk_VirtualDisk_ToString">ToString</a></td><td>
Displays drive information.
 (Overrides <a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#virtualdisk-class">Back to Top</a>

## Remarks


## See Also


#### Reference
<a href="N_DataTools_Interop_Disk">DataTools.Interop.Disk Namespace</a><br />