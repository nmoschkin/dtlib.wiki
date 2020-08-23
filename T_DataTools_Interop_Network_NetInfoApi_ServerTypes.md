# NetInfoApi.ServerTypes Enumeration
 

Windows Networking server/computer types.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Network">DataTools.Interop.Network</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum ServerTypes
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration ServerTypes
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Interop.Network.NetInfoApi.ServerTypes.Workstation">**Workstation**</td><td>1</td><td>A workstation.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.NetInfoApi.ServerTypes.Server">**Server**</td><td>2</td><td>A server.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.NetInfoApi.ServerTypes.SqlServer">**SqlServer**</td><td>4</td><td>A server running with Microsoft SQL Server.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.NetInfoApi.ServerTypes.DomainController">**DomainController**</td><td>8</td><td>A primary domain controller.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.NetInfoApi.ServerTypes.BackupDomainController">**BackupDomainController**</td><td>16</td><td>A backup domain controller.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.NetInfoApi.ServerTypes.TimeSource">**TimeSource**</td><td>32</td><td>A server running the Timesource service.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.NetInfoApi.ServerTypes.AFPServer">**AFPServer**</td><td>64</td><td>A server running the Apple Filing Protocol (AFP) file service.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.NetInfoApi.ServerTypes.Novell">**Novell**</td><td>128</td><td>A Novell server.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.NetInfoApi.ServerTypes.DomainMember">**DomainMember**</td><td>256</td><td>A LAN Manager 2.x domain member.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.NetInfoApi.ServerTypes.PrintQueueServer">**PrintQueueServer**</td><td>512</td><td>A server that shares a print queue.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.NetInfoApi.ServerTypes.DialInServer">**DialInServer**</td><td>1024</td><td>A server that runs a dial-in service.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.NetInfoApi.ServerTypes.XenixServer">**XenixServer**</td><td>2048</td><td>A Xenix or Unix server.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.NetInfoApi.ServerTypes.WindowsNT">**WindowsNT**</td><td>4096</td><td>A workstation or server.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.NetInfoApi.ServerTypes.WindowsForWorkgroups">**WindowsForWorkgroups**</td><td>8192</td><td>A computer that runs Windows for Workgroups.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.NetInfoApi.ServerTypes.NetwareFilePrintServer">**NetwareFilePrintServer**</td><td>16384</td><td>A server that runs the Microsoft File and Print for NetWare service.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.NetInfoApi.ServerTypes.NTServer">**NTServer**</td><td>32768</td><td>Any server that is not a domain controller.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.NetInfoApi.ServerTypes.PotentialBrowser">**PotentialBrowser**</td><td>65536</td><td>A computer that can run the browser service.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.NetInfoApi.ServerTypes.BackupBrowser">**BackupBrowser**</td><td>131072</td><td>A server running a browser service as backup.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.NetInfoApi.ServerTypes.MasterBrowser">**MasterBrowser**</td><td>262144</td><td>A server running the master browser service.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.NetInfoApi.ServerTypes.DomainMasterBrowser">**DomainMasterBrowser**</td><td>524288</td><td>A server running the domain master browser.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.NetInfoApi.ServerTypes.OSFServer">**OSFServer**</td><td>1048576</td><td>A computer that runs OSF.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.NetInfoApi.ServerTypes.VMSServer">**VMSServer**</td><td>2097152</td><td>A computer that runs VMS.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.NetInfoApi.ServerTypes.Windows">**Windows**</td><td>4194304</td><td>A computer that runs Windows.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.NetInfoApi.ServerTypes.DFSRootServer">**DFSRootServer**</td><td>8388608</td><td>A server that is the root of a DFS tree.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.NetInfoApi.ServerTypes.NTServerCluster">**NTServerCluster**</td><td>16777216</td><td>A server cluster available in the domain.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.NetInfoApi.ServerTypes.TerminalServer">**TerminalServer**</td><td>33554432</td><td>A server that runs the Terminal Server service.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.NetInfoApi.ServerTypes.NTVSServerCluster">**NTVSServerCluster**</td><td>67108864</td><td>Cluster virtual servers available in the domain.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.NetInfoApi.ServerTypes.DCEServer">**DCEServer**</td><td>268435456</td><td>A server that runs the DCE Directory and Security Services or equivalent.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.NetInfoApi.ServerTypes.AlternateTransport">**AlternateTransport**</td><td>536870912</td><td>A server that is returned by an alternate transport.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.NetInfoApi.ServerTypes.LocalListOnly">**LocalListOnly**</td><td>1073741824</td><td>A server that is maintained by the browser.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.NetInfoApi.ServerTypes.DomainEnum">**DomainEnum**</td><td>-2147483648</td><td>A primary domain.</td></tr></table>

## Remarks


## See Also


#### Reference
<a href="N_DataTools_Interop_Network">DataTools.Interop.Network Namespace</a><br />