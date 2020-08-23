# HidDeviceInfo Class
 

An object that represents a Human Interface Device USB device on the system.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_DataTools_Interop_DeviceInfo">DataTools.Interop.DeviceInfo</a><br />&nbsp;&nbsp;&nbsp;&nbsp;DataTools.Interop.Usb.HidDeviceInfo<br />
**Namespace:**&nbsp;<a href="N_DataTools_Interop_Usb">DataTools.Interop.Usb</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public class HidDeviceInfo : DeviceInfo
```

**VB**<br />
``` VB
Public Class HidDeviceInfo
	Inherits DeviceInfo
```

The HidDeviceInfo type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Usb_HidDeviceInfo__ctor">HidDeviceInfo</a></td><td>
Initializes a new instance of the HidDeviceInfo class</td></tr></table>&nbsp;
<a href="#hiddeviceinfo-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_BusType">BusType</a></td><td>
Returns the type of bus that the device is hosted on.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_Characteristics">Characteristics</a></td><td>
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
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Usb_HidDeviceInfo_FriendlyName">FriendlyName</a></td><td>
Returns the ProductString if available, or the FriendlyName, otherwise.
 (Overrides <a href="P_DataTools_Interop_DeviceInfo_FriendlyName">DeviceInfo.FriendlyName</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_HardwareIds">HardwareIds</a></td><td>
Gets all hardware Ids. Hardware Ids contain extractable data, including but not limited to device vendor id, device product id and USB HID page implementations.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Usb_HidDeviceInfo_HidManufacturer">HidManufacturer</a></td><td>
Returns the HID device manufacturer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Usb_HidDeviceInfo_HidUsageDescription">HidUsageDescription</a></td><td>
Returns the HID usage description.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Usb_HidDeviceInfo_HidUsagePage">HidUsagePage</a></td><td>
Returns the HID usage page type.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_InstallDate">InstallDate</a></td><td>
Retrieves the install date for the device.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_InstanceId">InstanceId</a></td><td>
Gets the device instance id which is unique and can be passed to RunDLL property sheet functions and to match children with their parents.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_LinkedChildren">LinkedChildren</a></td><td>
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
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_PDOName">PDOName</a></td><td>
Gets the PDO name. This value is used to match physical disk device instances with their respective interfaces.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Usb_HidDeviceInfo_PhysicalDescriptor">PhysicalDescriptor</a></td><td>
Returns the HID device physical descriptor.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_PhysicalPath">PhysicalPath</a></td><td>
Gets the binary physical path.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_Pid">Pid</a></td><td>
Gets the product id raw number.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_ProductId">ProductId</a></td><td>
Gets the product Id string, which may or may not be a number. If it is a number, it is returned as a 4-character (WORD) hexadecimal string.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Usb_HidDeviceInfo_ProductString">ProductString</a></td><td>
Returns the HID device product descriptor.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_RemovalPolicy">RemovalPolicy</a></td><td>
Specifies the removal policy of the device.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_SafeRemovalRequired">SafeRemovalRequired</a></td><td>
Specifies whether or not the device must be removed safely.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Usb_HidDeviceInfo_SerialNumber">SerialNumber</a></td><td>
Returns the HID device serial number.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_UINumber">UINumber</a></td><td>
Gets the UINumber
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_VendorId">VendorId</a></td><td>
Gets the vendor Id string, which may or may not be a number. If it is a number, it is returned as a 4-character (WORD) hexadecimal string.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_DeviceInfo_Vid">Vid</a></td><td>
Gets the vendor id raw number.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr></table>&nbsp;
<a href="#hiddeviceinfo-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_DeviceInfo_Equals">Equals</a></td><td>
Tests for device equality in a meaningful way. Every device has an instance id.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Usb_HidDeviceInfo_HidGetFeature_1">HidGetFeature(Byte, Int16)</a></td><td>
Returns the short value of a Hid feature code.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Usb_HidDeviceInfo_HidGetFeature_2">HidGetFeature(Byte, Int32)</a></td><td>
Returns the integer value of a Hid feature code.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Usb_HidDeviceInfo_HidGetFeature_3">HidGetFeature(Byte, Int64)</a></td><td>
Returns the long value of a Hid feature code.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Usb_HidDeviceInfo_HidGetFeature">HidGetFeature(Byte, Byte[], Int32)</a></td><td>
Returns the raw byte data for a Hid feature code.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Usb_HidDeviceInfo_HidSetFeature">HidSetFeature(Byte, Byte[])</a></td><td>
Sets the raw byte value of a Hid feature code.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Usb_HidDeviceInfo_HidSetFeature_1">HidSetFeature(Byte, Int16)</a></td><td>
Sets the short value of a Hid feature code.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Usb_HidDeviceInfo_HidSetFeature_2">HidSetFeature(Byte, Int32)</a></td><td>
Sets the integer value of a Hid feature code.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Usb_HidDeviceInfo_HidSetFeature_3">HidSetFeature(Byte, Int64)</a></td><td>
Sets the long value of a Hid feature code.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_DeviceInfo_ShowDevicePropertiesDialog">ShowDevicePropertiesDialog</a></td><td>
Display the system device properties dialog page for this device.
 (Inherited from <a href="T_DataTools_Interop_DeviceInfo">DeviceInfo</a>.)</td></tr></table>&nbsp;
<a href="#hiddeviceinfo-class">Back to Top</a>

## Remarks


## See Also


#### Reference
<a href="N_DataTools_Interop_Usb">DataTools.Interop.Usb Namespace</a><br />