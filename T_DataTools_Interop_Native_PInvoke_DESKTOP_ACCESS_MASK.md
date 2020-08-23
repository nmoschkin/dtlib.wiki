# PInvoke.DESKTOP_ACCESS_MASK Enumeration
 

\[Missing <summary> documentation for "T:DataTools.Interop.Native.PInvoke.DESKTOP_ACCESS_MASK"\]

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Native">DataTools.Interop.Native</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public enum DESKTOP_ACCESS_MASK
```

**VB**<br />
``` VB
Public Enumeration DESKTOP_ACCESS_MASK
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Interop.Native.PInvoke.DESKTOP_ACCESS_MASK.DELETE">**DELETE**</td><td>65536</td><td>Required to delete the object.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PInvoke.DESKTOP_ACCESS_MASK.READ_CONTROL">**READ_CONTROL**</td><td>131072</td><td>Required to read information in the security descriptor for the object, not including the information in the SACL. To read or write the SACL, you must request the ACCESS_SYSTEM_SECURITY access right. For more information, see SACL Access Right.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PInvoke.DESKTOP_ACCESS_MASK.SYNCHRONIZE">**SYNCHRONIZE**</td><td>1048576</td><td>Not supported for desktop objects.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PInvoke.DESKTOP_ACCESS_MASK.WRITE_DAC">**WRITE_DAC**</td><td>262144</td><td>Required to modify the DACL in the security descriptor for the object.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PInvoke.DESKTOP_ACCESS_MASK.WRITE_OWNER">**WRITE_OWNER**</td><td>524288</td><td>Required to change the owner in the security descriptor for the object.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PInvoke.DESKTOP_ACCESS_MASK.DESKTOP_CREATEMENU">**DESKTOP_CREATEMENU**</td><td>4</td><td>Required to create a menu on the desktop.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PInvoke.DESKTOP_ACCESS_MASK.DESKTOP_CREATEWINDOW">**DESKTOP_CREATEWINDOW**</td><td>2</td><td>Required to create a window on the desktop.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PInvoke.DESKTOP_ACCESS_MASK.DESKTOP_ENUMERATE">**DESKTOP_ENUMERATE**</td><td>64</td><td>Required for the desktop to be enumerated.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PInvoke.DESKTOP_ACCESS_MASK.DESKTOP_HOOKCONTROL">**DESKTOP_HOOKCONTROL**</td><td>8</td><td>Required to establish any of the window hooks.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PInvoke.DESKTOP_ACCESS_MASK.DESKTOP_JOURNALPLAYBACK">**DESKTOP_JOURNALPLAYBACK**</td><td>32</td><td>Required to perform journal playback on a desktop.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PInvoke.DESKTOP_ACCESS_MASK.DESKTOP_JOURNALRECORD">**DESKTOP_JOURNALRECORD**</td><td>16</td><td>Required to perform journal recording on a desktop.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PInvoke.DESKTOP_ACCESS_MASK.DESKTOP_READOBJECTS">**DESKTOP_READOBJECTS**</td><td>1</td><td>Required to read objects on the desktop.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PInvoke.DESKTOP_ACCESS_MASK.DESKTOP_SWITCHDESKTOP">**DESKTOP_SWITCHDESKTOP**</td><td>256</td><td>Required to activate the desktop using the SwitchDesktop function.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PInvoke.DESKTOP_ACCESS_MASK.DESKTOP_WRITEOBJECTS">**DESKTOP_WRITEOBJECTS**</td><td>128</td><td>Required to write objects on the desktop.</td></tr></table>

## See Also


#### Reference
<a href="N_DataTools_Interop_Native">DataTools.Interop.Native Namespace</a><br />