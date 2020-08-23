# PropertyDescriptionFormatOptions Enumeration
 

Delineates the format of a property string.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Native">DataTools.Interop.Native</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum PropertyDescriptionFormatOptions
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration PropertyDescriptionFormatOptions
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyDescriptionFormatOptions.None">**None**</td><td>0</td><td>The format settings specified in the property's .propdesc file.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyDescriptionFormatOptions.PrefixName">**PrefixName**</td><td>1</td><td>The value preceded with the property's display name.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyDescriptionFormatOptions.FileName">**FileName**</td><td>2</td><td>The string treated as a file name.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyDescriptionFormatOptions.AlwaysKB">**AlwaysKB**</td><td>4</td><td>The sizes displayed in kilobytes (KB), regardless of size.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyDescriptionFormatOptions.RightToLeft">**RightToLeft**</td><td>8</td><td>Reserved.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyDescriptionFormatOptions.ShortTime">**ShortTime**</td><td>16</td><td>The time displayed as 'hh:mm am/pm'.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyDescriptionFormatOptions.LongTime">**LongTime**</td><td>32</td><td>The time displayed as 'hh:mm:ss am/pm'.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyDescriptionFormatOptions.HideTime">**HideTime**</td><td>64</td><td>The time portion of date/time hidden.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyDescriptionFormatOptions.ShortDate">**ShortDate**</td><td>128</td><td>The date displayed as 'MM/DD/YY'. For example, '3/21/04'.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyDescriptionFormatOptions.LongDate">**LongDate**</td><td>256</td><td>The date displayed as 'DayOfWeek Month day, year'. For example, 'Monday, March 21, 2004'.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyDescriptionFormatOptions.HideDate">**HideDate**</td><td>512</td><td>The date portion of date/time hidden.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyDescriptionFormatOptions.RelativeDate">**RelativeDate**</td><td>1024</td><td>The friendly date descriptions, such as "Yesterday".</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyDescriptionFormatOptions.UseEditInvitation">**UseEditInvitation**</td><td>2048</td><td>The text displayed in a text box as a cue for the user, such as 'Enter your name'.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyDescriptionFormatOptions.ReadOnly">**ReadOnly**</td><td>4096</td><td>This flag requires UseEditInvitation to also be specified. When the formatting flags are ReadOnly | UseEditInvitation and the algorithm would have shown invitation text, a string is returned that indicates the value is "Unknown" instead of the invitation text.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyDescriptionFormatOptions.NoAutoReadingOrder">**NoAutoReadingOrder**</td><td>8192</td><td>The detection of the reading order is not automatic. Useful when converting to ANSI to omit the Unicode reading order characters.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PropertyDescriptionFormatOptions.SmartDateTime">**SmartDateTime**</td><td>16384</td><td>Smart display of DateTime values</td></tr></table>

## Remarks
Typically use one, or a bitwise combination of these flags, to specify the format. Some flags are mutually exclusive, so combinations like `ShortTime | LongTime | HideTime` are not allowed.

## See Also


#### Reference
<a href="N_DataTools_Interop_Native">DataTools.Interop.Native Namespace</a><br />