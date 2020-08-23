# IP_ADAPTER_ADDRESSES Structure
 

The almighty IP_ADAPTER_ADDRESSES structure.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Network">DataTools.Interop.Network</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
[TypeConverterAttribute(typeof(ExpandableObjectConverter))]
public struct IP_ADAPTER_ADDRESSES
```

**VB**<br />
``` VB
<TypeConverterAttribute(GetType(ExpandableObjectConverter))>
Public Structure IP_ADAPTER_ADDRESSES
```

The IP_ADAPTER_ADDRESSES type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.valuetype.equals#System_ValueType_Equals_System_Object_" target="_blank">Equals</a></td><td>
Indicates whether this instance and a specified object are equal.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.valuetype" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.valuetype.gethashcode#System_ValueType_GetHashCode" target="_blank">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.valuetype" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_ToString">ToString</a></td><td>
Returns the adapter's friendly name.
 (Overrides <a href="https://docs.microsoft.com/dotnet/api/system.valuetype.tostring#System_ValueType_ToString" target="_blank">ValueType.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#ip_adapter_addresses-structure">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_AdapterName">AdapterName</a></td><td>
The GUID name of the adapter.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_CompartmentId">CompartmentId</a></td><td>
Compartment ID</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_ConnectionType">ConnectionType</a></td><td>
Connection type</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_Description">Description</a></td><td>
This is always the friendly name of the hardware instance of the network adapter.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_Dhcp4Server">Dhcp4Server</a></td><td>
DHCP v4 server</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_Dhcpv6ClientDuid">Dhcpv6ClientDuid</a></td><td>
DHCP v6 Client DUID</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_Dhcpv6ClientDuidLength">Dhcpv6ClientDuidLength</a></td><td>
DHCP v6 DUID Length</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_Dhcpv6Iaid">Dhcpv6Iaid</a></td><td>
DHCP v6 AIID</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_Dhcpv6Server">Dhcpv6Server</a></td><td>
DHCP v6 server</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_DnsSuffix">DnsSuffix</a></td><td>
This is your domain name, typically your ISP (poolxxxx-verizon.net, 2wire.att.net, etc...)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_FirstAnycastAddress">FirstAnycastAddress</a></td><td>
First anycast address</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_FirstDnsServerAddress">FirstDnsServerAddress</a></td><td>
For DNS server address</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_FirstDnsSuffix">FirstDnsSuffix</a></td><td>
First DNS suffix</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_FirstGatewayAddress">FirstGatewayAddress</a></td><td>
First gateway address</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_FirstMulticastAddress">FirstMulticastAddress</a></td><td>
First multicast address</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_FirstPrefix">FirstPrefix</a></td><td>
First LPIP_ADAPTER_PREFIX</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_FirstUnicastAddress">FirstUnicastAddress</a></td><td>
What most people think of as their IP address is stored here, in a chain of addresses. The element in the structure typically refers to an IPv6 address, while the next one in the chain (FirstUnicastAddress.Next) referers to your IPv4 address.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_FirstWinsServerAddress">FirstWinsServerAddress</a></td><td>
First WINS server address</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_Flags">Flags</a></td><td>
The adapter's capabilities and flags.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_FriendlyName">FriendlyName</a></td><td>
Friendly name of the network connection (e.g. Ethernet 2, Wifi 1, etc..)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_Header">Header</a></td><td>
The header of type <a href="T_DataTools_Interop_Network_IP_ADAPTER_HEADER_UNION">IP_ADAPTER_HEADER_UNION</a></td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_IfType">IfType</a></td><td>
The adapter interface type. Typically either 'ETHERNET_CSMACD' for wired adapters and 'IEEE80211' for wifi adapters.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_Ipv4Metric">Ipv4Metric</a></td><td>
Ipv4 Metric</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_Ipv6IfIndex">Ipv6IfIndex</a></td><td>
Ipv6 Interface Index</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_Ipv6Metric">Ipv6Metric</a></td><td>
Ipv6 Metric</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_Luid">Luid</a></td><td>
LUID</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_Mtu">Mtu</a></td><td>
The maximum transmission unit of the connection.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_NetworkGuid">NetworkGuid</a></td><td>
Network GUID</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_Next">Next</a></td><td>
Pointer to the next IP_ADAPTER_ADDRESSES structure.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_OperStatus">OperStatus</a></td><td>
The current operational status (up/down) of the device.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_PhysicalAddress">PhysicalAddress</a></td><td>
The adapter's MAC address.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_PhysicalAddressLength">PhysicalAddressLength</a></td><td>
The length of the adapter's MAC address.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_ReceiveLinkSpeed">ReceiveLinkSpeed</a></td><td>
Receive link speed</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_TransmitLinkSpeed">TransmitLinkSpeed</a></td><td>
Transmit link speed</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_TunnelType">TunnelType</a></td><td>
Tunnel type</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES_ZoneIndices">ZoneIndices</a></td><td>
Zone indices</td></tr></table>&nbsp;
<a href="#ip_adapter_addresses-structure">Back to Top</a>

## Remarks
Do not use this structure with wanton abandon.

## See Also


#### Reference
<a href="N_DataTools_Interop_Network">DataTools.Interop.Network Namespace</a><br />