# StringBlobFormats Enumeration
 

\[Missing <summary> documentation for "T:DataTools.Memory.StringBlobFormats"\]

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public enum StringBlobFormats
```

**VB**<br />
``` VB
Public Enumeration StringBlobFormats
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Memory.StringBlobFormats.Quoted">**Quoted**</td><td>1</td><td>Each string will be quoted with double quotes.</td></tr><tr><td /><td target="F:DataTools.Memory.StringBlobFormats.Custom">**Custom**</td><td>8</td><td>Custom format. Format is provided by the user. No other options can be used with this option.</td></tr><tr><td /><td target="F:DataTools.Memory.StringBlobFormats.CustStrPos">**CustStrPos**</td><td>16</td><td>Only for use with Custom option. Formatting: %s - the string; %b - the first string only, %e - the last string only.</td></tr><tr><td /><td target="F:DataTools.Memory.StringBlobFormats.CrLf">**CrLf**</td><td>32</td><td>Treats each string element as a line of text.</td></tr></table>

## See Also


#### Reference
<a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />