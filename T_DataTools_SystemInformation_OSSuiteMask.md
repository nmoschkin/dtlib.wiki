# OSSuiteMask Enumeration
 

Windows operating system suite masks.

**Namespace:**&nbsp;<a href="N_DataTools_SystemInformation">DataTools.SystemInformation</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum OSSuiteMask
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration OSSuiteMask
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.SystemInformation.OSSuiteMask.BackOffice">**BackOffice**</td><td>4</td><td>Microsoft BackOffice components are installed.</td></tr><tr><td /><td target="F:DataTools.SystemInformation.OSSuiteMask.Blade">**Blade**</td><td>1024</td><td>Windows Server 2003, Web Edition is installed.</td></tr><tr><td /><td target="F:DataTools.SystemInformation.OSSuiteMask.ComputeServer">**ComputeServer**</td><td>16384</td><td>Windows Server 2003, Compute Cluster Edition is installed.</td></tr><tr><td /><td target="F:DataTools.SystemInformation.OSSuiteMask.DataCenter">**DataCenter**</td><td>128</td><td>Windows Server 2008 Datacenter, Windows Server 2003, Datacenter Edition, or Windows 2000 Datacenter Server is installed.</td></tr><tr><td /><td target="F:DataTools.SystemInformation.OSSuiteMask.Enterprise">**Enterprise**</td><td>2</td><td>Windows Server 2008 Enterprise, Windows Server 2003, Enterprise Edition, or Windows 2000 Advanced Server is installed. Refer to the Remarks section for more information about this bit flag.</td></tr><tr><td /><td target="F:DataTools.SystemInformation.OSSuiteMask.EmbeddedNT">**EmbeddedNT**</td><td>64</td><td>Windows XP Embedded is installed.</td></tr><tr><td /><td target="F:DataTools.SystemInformation.OSSuiteMask.Personal">**Personal**</td><td>512</td><td>Windows Vista Home Premium, Windows Vista Home Basic, or Windows XP Home Edition is installed.</td></tr><tr><td /><td target="F:DataTools.SystemInformation.OSSuiteMask.SingleUser">**SingleUser**</td><td>256</td><td>Remote Desktop is supported, but only one interactive session is supported. This value is set unless the system is running in application server mode.</td></tr><tr><td /><td target="F:DataTools.SystemInformation.OSSuiteMask.SmallBusiness">**SmallBusiness**</td><td>1</td><td>Microsoft Small Business Server was once installed on the system, but may have been upgraded to another version of Windows. Refer to the Remarks section for more information about this bit flag.</td></tr><tr><td /><td target="F:DataTools.SystemInformation.OSSuiteMask.SmallBusinessRestricted">**SmallBusinessRestricted**</td><td>32</td><td>Microsoft Small Business Server is installed with the restrictive client license in force. Refer to the Remarks section for more information about this bit flag.</td></tr><tr><td /><td target="F:DataTools.SystemInformation.OSSuiteMask.StorageServer">**StorageServer**</td><td>8192</td><td>Windows Storage Server 2003 R2 or Windows Storage Server 2003is installed.</td></tr><tr><td /><td target="F:DataTools.SystemInformation.OSSuiteMask.Terminal">**Terminal**</td><td>16</td><td>Terminal Services is installed. This value is always set. If TERMINAL is set but SINGLEUSERTS is not set, the system is running in application server mode.</td></tr><tr><td /><td target="F:DataTools.SystemInformation.OSSuiteMask.HomeServer">**HomeServer**</td><td>32768</td><td>Windows Home Server is installed.</td></tr></table>

## Remarks


## See Also


#### Reference
<a href="N_DataTools_SystemInformation">DataTools.SystemInformation Namespace</a><br />