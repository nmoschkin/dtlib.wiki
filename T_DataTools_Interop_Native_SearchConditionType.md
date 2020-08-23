# SearchConditionType Enumeration
 

Set of flags to be used with SearchConditionFactory.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Native">DataTools.Interop.Native</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public enum SearchConditionType
```

**VB**<br />
``` VB
Public Enumeration SearchConditionType
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Interop.Native.SearchConditionType.And">**And**</td><td>0</td><td>Indicates that the values of the subterms are combined by "AND".</td></tr><tr><td /><td target="F:DataTools.Interop.Native.SearchConditionType.Or">**Or**</td><td>1</td><td>Indicates that the values of the subterms are combined by "OR".</td></tr><tr><td /><td target="F:DataTools.Interop.Native.SearchConditionType.Not">**Not**</td><td>2</td><td>Indicates a "NOT" comparison of subterms.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.SearchConditionType.Leaf">**Leaf**</td><td>3</td><td>Indicates that the node is a comparison between a property and a constant value using a SearchConditionOperation.</td></tr></table>

## See Also


#### Reference
<a href="N_DataTools_Interop_Native">DataTools.Interop.Native Namespace</a><br />