# AccessModes Enumeration
 

\[Missing <summary> documentation for "T:DataTools.Interop.Native.AccessModes"\]

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Native">DataTools.Interop.Native</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum AccessModes
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration AccessModes
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Interop.Native.AccessModes.Direct">**Direct**</td><td>0</td><td>Indicates that, in direct mode, each change to a storage or stream element is written as it occurs.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.AccessModes.Transacted">**Transacted**</td><td>65536</td><td>Indicates that, in transacted mode, changes are buffered and written only if an explicit commit operation is called.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.AccessModes.Simple">**Simple**</td><td>134217728</td><td>Provides a faster implementation of a compound file in a limited, but frequently used, case.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.AccessModes.Read">**Read**</td><td>0</td><td>Indicates that the object is read-only, meaning that modifications cannot be made.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.AccessModes.Write">**Write**</td><td>1</td><td>Enables you to save changes to the object, but does not permit access to its data.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.AccessModes.ReadWrite">**ReadWrite**</td><td>2</td><td>Enables access and modification of object data.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.AccessModes.ShareDenyNone">**ShareDenyNone**</td><td>64</td><td>Specifies that subsequent openings of the object are not denied read or write access.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.AccessModes.ShareDenyRead">**ShareDenyRead**</td><td>48</td><td>Prevents others from subsequently opening the object in Read mode.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.AccessModes.ShareDenyWrite">**ShareDenyWrite**</td><td>32</td><td>Prevents others from subsequently opening the object for Write or ReadWrite access.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.AccessModes.ShareExclusive">**ShareExclusive**</td><td>16</td><td>Prevents others from subsequently opening the object in any mode.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.AccessModes.Priority">**Priority**</td><td>262144</td><td>Opens the storage object with exclusive access to the most recently committed version.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.AccessModes.DeleteOnRelease">**DeleteOnRelease**</td><td>67108864</td><td>Indicates that the underlying file is to be automatically destroyed when the root storage object is released. This feature is most useful for creating temporary files.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.AccessModes.NoScratch">**NoScratch**</td><td>1048576</td><td>Indicates that, in transacted mode, a temporary scratch file is usually used to save modifications until the Commit method is called. Specifying NoScratch permits the unused portion of the original file to be used as work space instead of creating a new file for that purpose.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.AccessModes.Create">**Create**</td><td>4096</td><td>Indicates that an existing storage object or stream should be removed before the new object replaces it.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.AccessModes.Convert">**Convert**</td><td>131072</td><td>Creates the new object while preserving existing data in a stream named "Contents".</td></tr><tr><td /><td target="F:DataTools.Interop.Native.AccessModes.FailIfThere">**FailIfThere**</td><td>0</td><td>Causes the create operation to fail if an existing object with the specified name exists.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.AccessModes.NoSnapshot">**NoSnapshot**</td><td>2097152</td><td>This flag is used when opening a storage object with Transacted and without ShareExclusive or ShareDenyWrite. In this case, specifying NoSnapshot prevents the system-provided implementation from creating a snapshot copy of the file. Instead, changes to the file are written to the end of the file.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.AccessModes.DirectSingleWriterMultipleReader">**DirectSingleWriterMultipleReader**</td><td>4194304</td><td>Supports direct mode for single-writer, multireader file operations.</td></tr></table>

## See Also


#### Reference
<a href="N_DataTools_Interop_Native">DataTools.Interop.Native Namespace</a><br />