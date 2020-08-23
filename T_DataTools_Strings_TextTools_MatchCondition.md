# TextTools.MatchCondition Enumeration
 

Match condition flags.

**Namespace:**&nbsp;<a href="N_DataTools_Strings">DataTools.Strings</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum MatchCondition
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration MatchCondition
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Strings.TextTools.MatchCondition.Exact">**Exact**</td><td>0</td><td>The match must be exact</td></tr><tr><td /><td target="F:DataTools.Strings.TextTools.MatchCondition.FirstOfSearch">**FirstOfSearch**</td><td>1</td><td>The match must be exact up until the length of the requested expression (if it is shorter than the matched index)</td></tr><tr><td /><td target="F:DataTools.Strings.TextTools.MatchCondition.FirstOfMatch">**FirstOfMatch**</td><td>2</td><td>The match must be exact up until the length of the matched index (if it is shorter than the search expression)</td></tr><tr><td /><td target="F:DataTools.Strings.TextTools.MatchCondition.ReturnString">**ReturnString**</td><td>4</td><td>Instead of returning the index matched, return the string</td></tr></table>

## Remarks


## See Also


#### Reference
<a href="N_DataTools_Strings">DataTools.Strings Namespace</a><br />