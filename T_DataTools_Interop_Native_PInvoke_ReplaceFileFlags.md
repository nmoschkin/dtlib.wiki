# PInvoke.ReplaceFileFlags Enumeration
 

\[Missing <summary> documentation for "T:DataTools.Interop.Native.PInvoke.ReplaceFileFlags"\]

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Native">DataTools.Interop.Native</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public enum ReplaceFileFlags
```

**VB**<br />
``` VB
Public Enumeration ReplaceFileFlags
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Interop.Native.PInvoke.ReplaceFileFlags.REPLACEFILE_WRITE_THROUGH">**REPLACEFILE_WRITE_THROUGH**</td><td>1</td><td>This value Is Not supported.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PInvoke.ReplaceFileFlags.REPLACEFILE_IGNORE_MERGE_ERRORS">**REPLACEFILE_IGNORE_MERGE_ERRORS**</td><td>2</td><td>Ignores errors that occur While merging information (such As attributes And ACLs) from the replaced file To the replacement file. Therefore, If you specify this flag And Do Not have WRITE_DAC access, the Function succeeds but the ACLs are Not preserved.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PInvoke.ReplaceFileFlags.REPLACEFILE_IGNORE_ACL_ERRORS">**REPLACEFILE_IGNORE_ACL_ERRORS**</td><td>4</td><td>Ignores errors that occur while merging ACL information from the replaced file to the replacement file. Therefore, if you specify this flag And do Not have WRITE_DAC access, the function succeeds but the ACLs are Not preserved. To compile an application that uses this value, define the _WIN32_WINNT macro as 0x0600 Or later. Windows Server 2003 And Windows XP:This value Is Not supported.</td></tr></table>

## See Also


#### Reference
<a href="N_DataTools_Interop_Native">DataTools.Interop.Native Namespace</a><br />