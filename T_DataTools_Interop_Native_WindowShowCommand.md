# WindowShowCommand Enumeration
 

Flags controlling the appearance of a window

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Native">DataTools.Interop.Native</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public enum WindowShowCommand
```

**VB**<br />
``` VB
Public Enumeration WindowShowCommand
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Interop.Native.WindowShowCommand.Hide">**Hide**</td><td>0</td><td>Hides the window and activates another window.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.WindowShowCommand.Normal">**Normal**</td><td>1</td><td>Activates and displays the window (including restoring it to its original size and position).</td></tr><tr><td /><td target="F:DataTools.Interop.Native.WindowShowCommand.Minimized">**Minimized**</td><td>2</td><td>Minimizes the window.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.WindowShowCommand.Maximized">**Maximized**</td><td>3</td><td>Maximizes the window.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.WindowShowCommand.ShowNoActivate">**ShowNoActivate**</td><td>4</td><td>Similar to Normal, except that the window is not activated.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.WindowShowCommand.Show">**Show**</td><td>5</td><td>Activates the window and displays it in its current size and position.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.WindowShowCommand.Minimize">**Minimize**</td><td>6</td><td>Minimizes the window and activates the next top-level window.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.WindowShowCommand.ShowMinimizedNoActivate">**ShowMinimizedNoActivate**</td><td>7</td><td>Minimizes the window and does not activate it.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.WindowShowCommand.ShowNA">**ShowNA**</td><td>8</td><td>Similar to Normal, except that the window is not activated.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.WindowShowCommand.Restore">**Restore**</td><td>9</td><td>Activates and displays the window, restoring it to its original size and position.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.WindowShowCommand.Default">**Default**</td><td>10</td><td>Sets the show state based on the initial value specified when the process was created.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.WindowShowCommand.ForceMinimize">**ForceMinimize**</td><td>11</td><td>Minimizes a window, even if the thread owning the window is not responding. Use this only to minimize windows from a different thread.</td></tr></table>

## See Also


#### Reference
<a href="N_DataTools_Interop_Native">DataTools.Interop.Native Namespace</a><br />