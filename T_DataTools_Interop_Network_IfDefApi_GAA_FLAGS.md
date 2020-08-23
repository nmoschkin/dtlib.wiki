# IfDefApi.GAA_FLAGS Enumeration
 

IP Adapter enumeration function flags.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Network">DataTools.Interop.Network</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum GAA_FLAGS
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration GAA_FLAGS
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Interop.Network.IfDefApi.GAA_FLAGS.GAA_FLAG_SKIP_UNICAST">**GAA_FLAG_SKIP_UNICAST**</td><td>1</td><td>Do not return unicast addresses.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.IfDefApi.GAA_FLAGS.GAA_FLAG_SKIP_ANYCAST">**GAA_FLAG_SKIP_ANYCAST**</td><td>2</td><td>Do not return IPv6 anycast addresses.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.IfDefApi.GAA_FLAGS.GAA_FLAG_SKIP_MULTICAST">**GAA_FLAG_SKIP_MULTICAST**</td><td>4</td><td>Do not return multicast addresses.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.IfDefApi.GAA_FLAGS.GAA_FLAG_SKIP_DNS_SERVER">**GAA_FLAG_SKIP_DNS_SERVER**</td><td>8</td><td>Do not return addresses of DNS servers.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.IfDefApi.GAA_FLAGS.GAA_FLAG_INCLUDE_PREFIX">**GAA_FLAG_INCLUDE_PREFIX**</td><td>16</td><td>Return a list of IP address prefixes on this adapter. When this flag is set, IP address prefixes are returned for both IPv6 and IPv4 addresses.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.IfDefApi.GAA_FLAGS.GAA_FLAG_SKIP_FRIENDLY_NAME">**GAA_FLAG_SKIP_FRIENDLY_NAME**</td><td>32</td><td>Do not return the adapter friendly name. This flag is supported on Windows XP with SP1 and later.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.IfDefApi.GAA_FLAGS.GAA_FLAG_INCLUDE_WINS_INFO">**GAA_FLAG_INCLUDE_WINS_INFO**</td><td>64</td><td>Return addresses of Windows Internet Name Service (WINS) servers.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.IfDefApi.GAA_FLAGS.GAA_FLAG_INCLUDE_GATEWAYS">**GAA_FLAG_INCLUDE_GATEWAYS**</td><td>128</td><td>Return the addresses of default gateways. This flag is supported on Windows Vista and later.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.IfDefApi.GAA_FLAGS.GAA_FLAG_INCLUDE_ALL_INTERFACES">**GAA_FLAG_INCLUDE_ALL_INTERFACES**</td><td>256</td><td>Return addresses for all NDIS interfaces. This flag is supported on Windows Vista and later.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.IfDefApi.GAA_FLAGS.GAA_FLAG_INCLUDE_ALL_COMPARTMENTS">**GAA_FLAG_INCLUDE_ALL_COMPARTMENTS**</td><td>512</td><td>Return addresses in all routing compartments.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.IfDefApi.GAA_FLAGS.GAA_FLAG_INCLUDE_TUNNEL_BINDINGORDER">**GAA_FLAG_INCLUDE_TUNNEL_BINDINGORDER**</td><td>1024</td><td>Return the adapter addresses sorted in tunnel binding order. This flag is supported on Windows Vista and later.</td></tr></table>

## Remarks


## See Also


#### Reference
<a href="N_DataTools_Interop_Network">DataTools.Interop.Network Namespace</a><br />