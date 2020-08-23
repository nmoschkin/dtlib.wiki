# PropertyConditionOperation Enumeration
 

Provides a set of flags to be used with IConditionFactory, ICondition, and IConditionGenerator to indicate the operation.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Native">DataTools.Interop.Native</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public enum PropertyConditionOperation
```

**VB**<br />
``` VB
Public Enumeration PropertyConditionOperation
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyConditionOperation.Implicit">**Implicit**</td><td>0</td><td>The implicit comparison between the value of the property and the value of the constant.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyConditionOperation.Equal">**Equal**</td><td>1</td><td>The value of the property and the value of the constant must be equal.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyConditionOperation.NotEqual">**NotEqual**</td><td>2</td><td>The value of the property and the value of the constant must not be equal.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyConditionOperation.LessThan">**LessThan**</td><td>3</td><td>The value of the property must be less than the value of the constant.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyConditionOperation.GreaterThan">**GreaterThan**</td><td>4</td><td>The value of the property must be greater than the value of the constant.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyConditionOperation.LessThanOrEqual">**LessThanOrEqual**</td><td>5</td><td>The value of the property must be less than or equal to the value of the constant.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyConditionOperation.GreaterThanOrEqual">**GreaterThanOrEqual**</td><td>6</td><td>The value of the property must be greater than or equal to the value of the constant.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyConditionOperation.ValueStartsWith">**ValueStartsWith**</td><td>7</td><td>The value of the property must begin with the value of the constant.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyConditionOperation.ValueEndsWith">**ValueEndsWith**</td><td>8</td><td>The value of the property must end with the value of the constant.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyConditionOperation.ValueContains">**ValueContains**</td><td>9</td><td>The value of the property must contain the value of the constant.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyConditionOperation.ValueNotContains">**ValueNotContains**</td><td>10</td><td>The value of the property must not contain the value of the constant.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyConditionOperation.DOSWildCards">**DOSWildCards**</td><td>11</td><td>The value of the property must match the value of the constant, where '?' matches any single character and '*' matches any sequence of characters.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyConditionOperation.WordEqual">**WordEqual**</td><td>12</td><td>The value of the property must contain a word that is the value of the constant.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyConditionOperation.WordStartsWith">**WordStartsWith**</td><td>13</td><td>The value of the property must contain a word that begins with the value of the constant.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyConditionOperation.ApplicationSpecific">**ApplicationSpecific**</td><td>14</td><td>The application is free to interpret this in any suitable way.</td></tr></table>

## See Also


#### Reference
<a href="N_DataTools_Interop_Native">DataTools.Interop.Native Namespace</a><br />