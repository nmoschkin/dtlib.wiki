# AdapterWrap.NetworkAdapter Class
 

Managed wrapper class for the native network adapter information API.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />&nbsp;&nbsp;DataTools.Interop.Network.AdapterWrap.NetworkAdapter<br />
**Namespace:**&nbsp;<a href="N_DataTools_Interop_Network">DataTools.Interop.Network</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public sealed class NetworkAdapter : IDisposable, 
	INotifyPropertyChanged
```

**VB**<br />
``` VB
Public NotInheritable Class NetworkAdapter
	Implements IDisposable, INotifyPropertyChanged
```

The AdapterWrap.NetworkAdapter type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Network_AdapterWrap_NetworkAdapter_AdapterName">AdapterName</a></td><td>
The GUID adapter name.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Network_AdapterWrap_NetworkAdapter_CanShowDeviceDialog">CanShowDeviceDialog</a></td><td>
Is true if the device dialog can be displayed for this adapter.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Network_AdapterWrap_NetworkAdapter_CanShowNetworkDialogs">CanShowNetworkDialogs</a></td><td>
Is true if this device can display the network dialogs.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Network_AdapterWrap_NetworkAdapter_Description">Description</a></td><td>
This is always the friendly name of the device instance of the network adapter.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Network_AdapterWrap_NetworkAdapter_DeviceIcon">DeviceIcon</a></td><td>
Returns a BitmapSource of the device's icon.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Network_AdapterWrap_NetworkAdapter_DeviceInfo">DeviceInfo</a></td><td>
Retrieves the DeviceInfo object for the system device instance of the network adapter.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Network_AdapterWrap_NetworkAdapter_DnsSuffix">DnsSuffix</a></td><td>
Dns Suffix. This is typically the name of your ISP's internal domain if you are connected to an ISP.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Network_AdapterWrap_NetworkAdapter_FirstAnycastAddress">FirstAnycastAddress</a></td><td>
The first Anycast address.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Network_AdapterWrap_NetworkAdapter_FirstDnsServerAddress">FirstDnsServerAddress</a></td><td>
First Dns server address.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Network_AdapterWrap_NetworkAdapter_FirstMulticastAddress">FirstMulticastAddress</a></td><td>
First multicast address.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Network_AdapterWrap_NetworkAdapter_FirstUnicastAddress">FirstUnicastAddress</a></td><td>
The first IP address of this device. Usually IPv6. The IPv4 address resides at FirstUnicastAddress.Next.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Network_AdapterWrap_NetworkAdapter_Flags">Flags</a></td><td>
Adapter configuration flags and capabilities.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Network_AdapterWrap_NetworkAdapter_FriendlyName">FriendlyName</a></td><td>
Friendly name of the network connection (Ethernet 1, WiFi 2, etc).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Network_AdapterWrap_NetworkAdapter_IfType">IfType</a></td><td>
Interface type.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Network_AdapterWrap_NetworkAdapter_Mtu">Mtu</a></td><td>
Maximum transmission unit, in bytes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Network_AdapterWrap_NetworkAdapter_OperStatus">OperStatus</a></td><td>
Operational status.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Network_AdapterWrap_NetworkAdapter_PhysicalAddress">PhysicalAddress</a></td><td>
The MAC address of the adapter.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Network_AdapterWrap_NetworkAdapter_ReceiveLinkSpeed">ReceiveLinkSpeed</a></td><td>
Current downstream link speed (in bytes).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Network_AdapterWrap_NetworkAdapter_TransmitLinkSpeed">TransmitLinkSpeed</a></td><td>
Current upstream link speed (in bytes).</td></tr></table>&nbsp;
<a href="#adapterwrap.networkadapter-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Network_AdapterWrap_NetworkAdapter_Dispose">Dispose</a></td><td>
Releases all resources used by the AdapterWrap.NetworkAdapter</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Network_AdapterWrap_NetworkAdapter_ShowConnectionPropertiesDialog">ShowConnectionPropertiesDialog</a></td><td>
Raise the connection properties dialog. This may throw the UAC.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Network_AdapterWrap_NetworkAdapter_ShowDevicePropertiesDialog">ShowDevicePropertiesDialog</a></td><td>
Raise the device properties dialog.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Network_AdapterWrap_NetworkAdapter_ShowNetworkStatusDialog">ShowNetworkStatusDialog</a></td><td>
Raise the connection status dialog.</td></tr></table>&nbsp;
<a href="#adapterwrap.networkadapter-class">Back to Top</a>

## Remarks


## See Also


#### Reference
<a href="N_DataTools_Interop_Network">DataTools.Interop.Network Namespace</a><br />