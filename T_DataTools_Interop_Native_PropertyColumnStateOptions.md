# PropertyColumnStateOptions Enumeration
 

Describes how a property should be treated for display purposes.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Native">DataTools.Interop.Native</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum PropertyColumnStateOptions
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration PropertyColumnStateOptions
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyColumnStateOptions.None">**None**</td><td>0</td><td>Default value</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyColumnStateOptions.StringType">**StringType**</td><td>1</td><td>The value is displayed as a string.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyColumnStateOptions.IntegerType">**IntegerType**</td><td>2</td><td>The value is displayed as an integer.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyColumnStateOptions.DateType">**DateType**</td><td>3</td><td>The value is displayed as a date/time.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyColumnStateOptions.TypeMask">**TypeMask**</td><td>15</td><td>A mask for display type values StringType, IntegerType, and DateType.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyColumnStateOptions.OnByDefault">**OnByDefault**</td><td>16</td><td>The column should be on by default in Details view.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyColumnStateOptions.Slow">**Slow**</td><td>32</td><td>Will be slow to compute. Perform on a background thread.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyColumnStateOptions.Extended">**Extended**</td><td>64</td><td>Provided by a handler, not the folder.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyColumnStateOptions.SecondaryUI">**SecondaryUI**</td><td>128</td><td>Not displayed in the context menu, but is listed in the More... dialog.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyColumnStateOptions.Hidden">**Hidden**</td><td>256</td><td>Not displayed in the user interface (I).</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyColumnStateOptions.PreferVariantCompare">**PreferVariantCompare**</td><td>512</td><td>VarCmp produces same result as IShellFolder::CompareIDs.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyColumnStateOptions.PreferFormatForDisplay">**PreferFormatForDisplay**</td><td>1024</td><td>PSFormatForDisplay produces same result as IShellFolder::CompareIDs.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyColumnStateOptions.NoSortByFolders">**NoSortByFolders**</td><td>2048</td><td>Do not sort folders separately.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyColumnStateOptions.ViewOnly">**ViewOnly**</td><td>65536</td><td>Only displayed in the UI.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyColumnStateOptions.BatchRead">**BatchRead**</td><td>131072</td><td>Marks columns with values that should be read in a batch.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyColumnStateOptions.NoGroupBy">**NoGroupBy**</td><td>262144</td><td>Grouping is disabled for this column.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyColumnStateOptions.FixedWidth">**FixedWidth**</td><td>4096</td><td>Can't resize the column.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyColumnStateOptions.NoDpiScale">**NoDpiScale**</td><td>8192</td><td>The width is the same in all dots per inch (dpi)s.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyColumnStateOptions.FixedRatio">**FixedRatio**</td><td>16384</td><td>Fixed width and height ratio.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyColumnStateOptions.DisplayMask">**DisplayMask**</td><td>61440</td><td>Filters out new display flags.</td></tr></table>

## See Also


#### Reference
<a href="N_DataTools_Interop_Native">DataTools.Interop.Native Namespace</a><br />