# PropertyTypeOptions Enumeration
 

Describes the attributes of the `typeInfo` element in the property's `.propdesc` file.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Native">DataTools.Interop.Native</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum PropertyTypeOptions
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration PropertyTypeOptions
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyTypeOptions.None">**None**</td><td>0</td><td>The property uses the default values for all attributes.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyTypeOptions.MultipleValues">**MultipleValues**</td><td>1</td><td>The property can have multiple values.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyTypeOptions.IsInnate">**IsInnate**</td><td>2</td><td>This property cannot be written to.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyTypeOptions.IsGroup">**IsGroup**</td><td>4</td><td>The property is a group heading.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyTypeOptions.CanGroupBy">**CanGroupBy**</td><td>8</td><td>The user can group by this property.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyTypeOptions.CanStackBy">**CanStackBy**</td><td>16</td><td>The user can stack by this property.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyTypeOptions.IsTreeProperty">**IsTreeProperty**</td><td>32</td><td>This property contains a hierarchy.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyTypeOptions.IncludeInFullTextQuery">**IncludeInFullTextQuery**</td><td>64</td><td>Include this property in any full text query that is performed.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyTypeOptions.IsViewable">**IsViewable**</td><td>128</td><td>This property is meant to be viewed by the user.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyTypeOptions.IsQueryable">**IsQueryable**</td><td>256</td><td>This property is included in the list of properties that can be queried.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyTypeOptions.CanBePurged">**CanBePurged**</td><td>512</td><td>Used with an innate property (that is, a value calculated from other property values) to indicate that it can be deleted.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyTypeOptions.IsSystemProperty">**IsSystemProperty**</td><td>-2147483648</td><td>This property is owned by the system.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyTypeOptions.MaskAll">**MaskAll**</td><td>-2147483137</td><td>A mask used to retrieve all flags.</td></tr></table>

## See Also


#### Reference
<a href="N_DataTools_Interop_Native">DataTools.Interop.Native Namespace</a><br />