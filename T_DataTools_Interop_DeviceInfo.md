# DeviceInfo Class
 

An object that represents a hardware device on the system.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />&nbsp;&nbsp;DataTools.Interop.DeviceInfo<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DataTools_Interop_Disk_DiskDeviceInfo">DataTools.Interop.Disk.DiskDeviceInfo</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DataTools_Interop_Printers_PrinterDeviceInfo">DataTools.Interop.Printers.PrinterDeviceInfo</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DataTools_Interop_Usb_HidDeviceInfo">DataTools.Interop.Usb.HidDeviceInfo</a><br />
**Namespace:**&nbsp;<a href="N_DataTools_Interop">DataTools.Interop</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
[TypeConverterAttribute(typeof(ExpandableObjectConverter))]
public class DeviceInfo
```

**VB**<br />
``` VB
<TypeConverterAttribute(GetType(ExpandableObjectConverter))>
Public Class DeviceInfo
```

The DeviceInfo type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_DeviceInfo__ctor">DeviceInfo</a></td><td>
Initializes a new instance of the DeviceInfo class</td></tr></table>&nbsp;
<a href="#deviceinfo-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_BusType">BusType</a></td><td>
Returns the type of bus that the device is hosted on.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_Characteristics">Characteristics</a></td><td>
Retrieves any device characteristcs associated with the device.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_Children">Children</a></td><td>
Returns all child instance ids of this device.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_ClassDescription">ClassDescription</a></td><td>
Gets the device class description.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_ClassName">ClassName</a></td><td>
Gets the device class name.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_ContainerId">ContainerId</a></td><td>
Gets the hardware container Id.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_Description">Description</a></td><td>
Gets the description of the device.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_DeviceClass">DeviceClass</a></td><td>
Gets the device class type.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_DeviceClassDescription">DeviceClassDescription</a></td><td>
Returns a detailed description of the device class.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_DeviceClassGuid">DeviceClassGuid</a></td><td>
Gets the device class guid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_DeviceClassIcon">DeviceClassIcon</a></td><td>
Gets the device class icon.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_DeviceIcon">DeviceIcon</a></td><td>
Retrieve a WPF BitmapSource image for use in binding.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_DeviceInterfaceClass">DeviceInterfaceClass</a></td><td>
Gets the device class type.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_DeviceInterfaceClassGuid">DeviceInterfaceClassGuid</a></td><td>
Gets the device interface class guid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_DevicePath">DevicePath</a></td><td>
Get the physical device path that can be used by CreateFile</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_FriendlyName">FriendlyName</a></td><td>
Gets the friendly name for the device</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_HardwareIds">HardwareIds</a></td><td>
Gets all hardware Ids. Hardware Ids contain extractable data, including but not limited to device vendor id, device product id and USB HID page implementations.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_InstallDate">InstallDate</a></td><td>
Retrieves the install date for the device.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_InstanceId">InstanceId</a></td><td>
Gets the device instance id which is unique and can be passed to RunDLL property sheet functions and to match children with their parents.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_LinkedChildren">LinkedChildren</a></td><td>
Array of linked child DeviceInfo objects.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_LinkedParent">LinkedParent</a></td><td>
The linked parent DeviceInfo object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_LocationInfo">LocationInfo</a></td><td>
Gets location information.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_LocationPaths">LocationPaths</a></td><td>
Gets all hardware location paths.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_Manufacturer">Manufacturer</a></td><td>
Gets the manufacturer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_ModelId">ModelId</a></td><td>
Gets the Model Id.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_Parent">Parent</a></td><td>
Returns the parent instance id of this device.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_PDOName">PDOName</a></td><td>
Gets the PDO name. This value is used to match physical disk device instances with their respective interfaces.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_PhysicalPath">PhysicalPath</a></td><td>
Gets the binary physical path.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_Pid">Pid</a></td><td>
Gets the product id raw number.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_ProductId">ProductId</a></td><td>
Gets the product Id string, which may or may not be a number. If it is a number, it is returned as a 4-character (WORD) hexadecimal string.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_RemovalPolicy">RemovalPolicy</a></td><td>
Specifies the removal policy of the device.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_SafeRemovalRequired">SafeRemovalRequired</a></td><td>
Specifies whether or not the device must be removed safely.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_UIDescription">UIDescription</a></td><td>
Returns a description of the device. The default is the value of ToString().</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_UINumber">UINumber</a></td><td>
Gets the UINumber</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_VendorId">VendorId</a></td><td>
Gets the vendor Id string, which may or may not be a number. If it is a number, it is returned as a 4-character (WORD) hexadecimal string.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_Vid">Vid</a></td><td>
Gets the vendor id raw number.</td></tr></table>&nbsp;
<a href="#deviceinfo-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_DeviceInfo_Equals">Equals</a></td><td>
Tests for device equality in a meaningful way. Every device has an instance id.
 (Overrides <a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_DeviceInfo_LinkDevices">LinkDevices</a></td><td>
Link all devices in an array of DeviceInfo objects with their relative parent and child objects.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DataTools_Interop_DeviceInfo_ParseHw">ParseHw</a></td><td>
Parses the hardware Id.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_DeviceInfo_ShowDevicePropertiesDialog">ShowDevicePropertiesDialog</a></td><td>
Display the system device properties dialog page for this device.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_DeviceInfo_ToString">ToString</a></td><td>
Returns a string representation of this object
 (Overrides <a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#deviceinfo-class">Back to Top</a>

## Remarks


## See Also


#### Reference
<a href="N_DataTools_Interop">DataTools.Interop Namespace</a><br />