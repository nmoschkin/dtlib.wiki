# PropertyViewOptions Enumeration
 

Associates property names with property description list strings.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Native">DataTools.Interop.Native</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum PropertyViewOptions
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration PropertyViewOptions
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyViewOptions.None">**None**</td><td>0</td><td>The property is shown by default.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyViewOptions.CenterAlign">**CenterAlign**</td><td>1</td><td>The property is centered.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyViewOptions.RightAlign">**RightAlign**</td><td>2</td><td>The property is right aligned.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyViewOptions.BeginNewGroup">**BeginNewGroup**</td><td>4</td><td>The property is shown as the beginning of the next collection of properties in the view.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyViewOptions.FillArea">**FillArea**</td><td>8</td><td>The remainder of the view area is filled with the content of this property.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyViewOptions.SortDescending">**SortDescending**</td><td>16</td><td>The property is reverse sorted if it is a property in a list of sorted properties.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyViewOptions.ShowOnlyIfPresent">**ShowOnlyIfPresent**</td><td>32</td><td>The property is only shown if it is present.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyViewOptions.ShowByDefault">**ShowByDefault**</td><td>64</td><td>The property is shown by default in a view (where applicable).</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyViewOptions.ShowInPrimaryList">**ShowInPrimaryList**</td><td>128</td><td>The property is shown by default in primary column selection user interface (I).</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyViewOptions.ShowInSecondaryList">**ShowInSecondaryList**</td><td>256</td><td>The property is shown by default in secondary column selection UI.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyViewOptions.HideLabel">**HideLabel**</td><td>512</td><td>The label is hidden if the view is normally inclined to show the label.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyViewOptions.Hidden">**Hidden**</td><td>2048</td><td>The property is not displayed as a column in the UI.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyViewOptions.CanWrap">**CanWrap**</td><td>4096</td><td>The property is wrapped to the next row.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyViewOptions.MaskAll">**MaskAll**</td><td>1023</td><td>A mask used to retrieve all flags.</td></tr></table>

## See Also


#### Reference
<a href="N_DataTools_Interop_Native">DataTools.Interop.Native Namespace</a><br />