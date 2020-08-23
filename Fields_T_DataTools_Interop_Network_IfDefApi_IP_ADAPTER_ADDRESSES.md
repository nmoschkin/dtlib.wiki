# IP_ADAPTER_ADDRESSES Fields
 

The <a href="T_DataTools_Interop_Network_IfDefApi_IP_ADAPTER_ADDRESSES">IfDefApi.IP_ADAPTER_ADDRESSES</a> type exposes the following members.


## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IfDefApi_IP_ADAPTER_ADDRESSES_AdapterName">AdapterName</a></td><td>
The GUID name of the adapter.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IfDefApi_IP_ADAPTER_ADDRESSES_Description">Description</a></td><td>
This is always the friendly name of the hardware instance of the network adapter.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IfDefApi_IP_ADAPTER_ADDRESSES_DnsSuffix">DnsSuffix</a></td><td>
This is your domain name, typically your ISP (poolxxxx-verizon.net, 2wire.att.net, etc...)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IfDefApi_IP_ADAPTER_ADDRESSES_FirstUnicastAddress">FirstUnicastAddress</a></td><td>
What most people think of as their IP address is stored here, in a chain of addresses. The element in the structure typically refers to an IPv6 address, while the next one in the chain (FirstUnicastAddress.Next) referers to your IPv4 address.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IfDefApi_IP_ADAPTER_ADDRESSES_Flags">Flags</a></td><td>
The adapter's capabilities and flags.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IfDefApi_IP_ADAPTER_ADDRESSES_FriendlyName">FriendlyName</a></td><td>
Friendly name of the network connection (e.g. Ethernet 2, Wifi 1, etc..)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IfDefApi_IP_ADAPTER_ADDRESSES_IfType">IfType</a></td><td>
The adapter interface type. Typically either 'ETHERNET_CSMACD' for wired adapters and 'IEEE80211' for wifi adapters.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IfDefApi_IP_ADAPTER_ADDRESSES_Mtu">Mtu</a></td><td>
The maximum transmission unit of the connection.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IfDefApi_IP_ADAPTER_ADDRESSES_Next">Next</a></td><td>
Pointer to the next IP_ADAPTER_ADDRESSES structure.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IfDefApi_IP_ADAPTER_ADDRESSES_OperStatus">OperStatus</a></td><td>
The current operational status (up/down) of the device.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IfDefApi_IP_ADAPTER_ADDRESSES_PhysicalAddress">PhysicalAddress</a></td><td>
The adapter's MAC address.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DataTools_Interop_Network_IfDefApi_IP_ADAPTER_ADDRESSES_PhysicalAddressLength">PhysicalAddressLength</a></td><td>
The length of the adapter's MAC address.</td></tr></table>&nbsp;
<a href="#ip_adapter_addresses-fields">Back to Top</a>

## See Also


#### Reference
<a href="T_DataTools_Interop_Network_IfDefApi_IP_ADAPTER_ADDRESSES">IfDefApi.IP_ADAPTER_ADDRESSES Structure</a><br /><a href="N_DataTools_Interop_Network">DataTools.Interop.Network Namespace</a><br />