# PropertyAggregationType Enumeration
 

Property Aggregation Type

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Native">DataTools.Interop.Native</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public enum PropertyAggregationType
```

**VB**<br />
``` VB
Public Enumeration PropertyAggregationType
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyAggregationType.Default">**Default**</td><td>0</td><td>The string "Multiple Values" is displayed.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyAggregationType.First">**First**</td><td>1</td><td>The first value in the selection is displayed.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyAggregationType.Sum">**Sum**</td><td>2</td><td>The sum of the selected values is displayed. This flag is never returned for data types VT_LPWSTR, VT_BOOL, and VT_FILETIME.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyAggregationType.Average">**Average**</td><td>3</td><td>The numerical average of the selected values is displayed. This flag is never returned for data types VT_LPWSTR, VT_BOOL, and VT_FILETIME.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyAggregationType.DateRange">**DateRange**</td><td>4</td><td>The date range of the selected values is displayed. This flag is only returned for values of the VT_FILETIME data type.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyAggregationType.Union">**Union**</td><td>5</td><td>A concatenated string of all the values is displayed. The order of individual values in the string is undefined. The concatenated string omits duplicate values; if a value occurs more than once, it only appears a single time in the concatenated string.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyAggregationType.Max">**Max**</td><td>6</td><td>The highest of the selected values is displayed.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyAggregationType.Min">**Min**</td><td>7</td><td>The lowest of the selected values is displayed.</td></tr></table>

## See Also


#### Reference
<a href="N_DataTools_Interop_Native">DataTools.Interop.Native Namespace</a><br />