# ExtendedNameFormat Enumeration
 

Extended username formats. In Workgroups, only NameSamCompatible is supported.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Network">DataTools.Interop.Network</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public enum ExtendedNameFormat
```

**VB**<br />
``` VB
Public Enumeration ExtendedNameFormat
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Interop.Network.ExtendedNameFormat.NameUnknown">**NameUnknown**</td><td>0</td><td>Unknown/invalid format.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.ExtendedNameFormat.NameFullyQualifiedDN">**NameFullyQualifiedDN**</td><td>1</td><td>Fully-qualified domain name.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.ExtendedNameFormat.NameSamCompatible">**NameSamCompatible**</td><td>2</td><td>Windows-networking SAM-compatible MACHINE\User formatted string. This parameter is valid for Workgroups.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.ExtendedNameFormat.NameDisplay">**NameDisplay**</td><td>3</td><td>Display name.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.ExtendedNameFormat.NameUniqueId">**NameUniqueId**</td><td>6</td><td>The user's unique Id.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.ExtendedNameFormat.NameCanonical">**NameCanonical**</td><td>7</td><td>The canonical name of the user. This usually means all high-bit Unicode characters have been converted to their lower-order representations and the string has been normalized to UTF-8 or ASCII as much as possible, including case-hardening.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.ExtendedNameFormat.NameUserPrincipal">**NameUserPrincipal**</td><td>8</td><td>The user principal.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.ExtendedNameFormat.NameCanonicalEx">**NameCanonicalEx**</td><td>9</td><td>Extended formatting canonical name.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.ExtendedNameFormat.NameServicePrincipal">**NameServicePrincipal**</td><td>10</td><td>Service principal.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.ExtendedNameFormat.NameDnsDomain">**NameDnsDomain**</td><td>12</td><td>The Dns domain.</td></tr></table>

## Remarks


## See Also


#### Reference
<a href="N_DataTools_Interop_Network">DataTools.Interop.Network Namespace</a><br />