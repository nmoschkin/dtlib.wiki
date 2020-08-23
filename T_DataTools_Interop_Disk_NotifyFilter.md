# NotifyFilter Enumeration
 

Sets the filter criteria for directory change notifications.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Disk">DataTools.Interop.Disk</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum NotifyFilter
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration NotifyFilter
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Interop.Disk.NotifyFilter.NotifyFileRename">**NotifyFileRename**</td><td>1</td><td>Any file name change in the watched directory or subtree causes a change notification wait operation to return. Changes include renaming, creating, or deleting a file.</td></tr><tr><td /><td target="F:DataTools.Interop.Disk.NotifyFilter.NotifyDirectoryRename">**NotifyDirectoryRename**</td><td>2</td><td>Any directory-name change in the watched directory or subtree causes a change notification wait operation to return. Changes include creating or deleting a directory.</td></tr><tr><td /><td target="F:DataTools.Interop.Disk.NotifyFilter.NotifyAttributesChange">**NotifyAttributesChange**</td><td>4</td><td>Any attribute change in the watched directory or subtree causes a change notification wait operation to return.</td></tr><tr><td /><td target="F:DataTools.Interop.Disk.NotifyFilter.NotifySizeChange">**NotifySizeChange**</td><td>8</td><td>Any file-size change in the watched directory or subtree causes a change notification wait operation to return. The operating system detects a change in file size only when the file is written to the disk. For operating systems that use extensive caching, detection occurs only when the cache is sufficiently flushed.</td></tr><tr><td /><td target="F:DataTools.Interop.Disk.NotifyFilter.NotifyWrite">**NotifyWrite**</td><td>16</td><td>Any change to the last write-time of files in the watched directory or subtree causes a change notification wait operation to return. The operating system detects a change to the last write-time only when the file is written to the disk. For operating systems that use extensive caching, detection occurs only when the cache is sufficiently flushed.</td></tr><tr><td /><td target="F:DataTools.Interop.Disk.NotifyFilter.NotifyAccess">**NotifyAccess**</td><td>32</td><td>Any change to the last access time of files in the watched directory or subtree causes a change notification wait operation to return.</td></tr><tr><td /><td target="F:DataTools.Interop.Disk.NotifyFilter.NotifyCreate">**NotifyCreate**</td><td>64</td><td>Any change to the creation time of files in the watched directory or subtree causes a change notification wait operation to return.</td></tr><tr><td /><td target="F:DataTools.Interop.Disk.NotifyFilter.NotifySecurityChange">**NotifySecurityChange**</td><td>256</td><td>Any security-descriptor change in the watched directory or subtree causes a change notification wait operation to return.</td></tr></table>

## Remarks


## See Also


#### Reference
<a href="N_DataTools_Interop_Disk">DataTools.Interop.Disk Namespace</a><br />