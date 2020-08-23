# TextTools Class
 

A large collection of text processing tools.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />&nbsp;&nbsp;DataTools.Strings.TextTools<br />
**Namespace:**&nbsp;<a href="N_DataTools_Strings">DataTools.Strings</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public sealed class TextTools
```

**VB**<br />
``` VB
Public NotInheritable Class TextTools
```

The TextTools type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_BatchBetween">BatchBetween</a></td><td>
Batches TextBetween calls, and separates all text before, between, and after each separator pair.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_BatchLink">BatchLink</a></td><td>
Link an array of strings together, separated by the specified separator.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_BatchParse">BatchParse</a></td><td>
A new implementation of BatchParse designed to be much faster (and thread-safe) See <a href="M_DataTools_Strings_TextTools_BatchParse">BatchParse(String, String, Boolean, Boolean, Char, Char, Boolean, Boolean, Boolean)</a> for more information.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_Bracket">Bracket</a></td><td>
Get all text within the first occurance of a specified bracket set. Discards text outside.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_CamelCase">CamelCase</a></td><td>
Convert spaced or underscored lines to camel case. This function is an alias for TitleCase.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_CleanExtension">CleanExtension</a></td><td>
Gets a clean filename extension from a string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_CompareBytes">CompareBytes</a></td><td>
Compares two array of bytes for equality.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_CountChar">CountChar</a></td><td>
Counts occurrences of 'character'</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_DblQuote">DblQuote</a></td><td>
Returns the string in double quotes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_Filter">Filter</a></td><td>
Filters text using odd pairs of characters, when the beginning and end bounds have different constituents.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_FVal">FVal</a></td><td>
A better Val() function. Will parse hexadecimal with 0x or &H markers, octal with &O markers or binary digits with a 'b' marker.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_GetEnumDescription">GetEnumDescription</a></td><td>
Gets the value of the DescriptionAttribute of an enumeration member</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_GetLines">GetLines</a></td><td>
Returns all lines in a string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_GetMemberDescription">GetMemberDescription</a></td><td>
Gets value of the DescriptionAttribute for an instance member of an object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_GetStaticMemberDescription">GetStaticMemberDescription</a></td><td>
Gets value of the DescriptionAttribute for a static member of an object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_IsAllNumbers">IsAllNumbers</a></td><td>
Determine if a string consists only of numbers.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_IsByteArray">IsByteArray</a></td><td>
Returns true if the given object is a byte array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_IsCaps">IsCaps</a></td><td>
Returns 'true' if the string is in all capitals.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_IsHex">IsHex</a></td><td>
Returns true if the value in a hexadecimal number. Accepts &H and 0x prefixes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_IsHexQ">IsHexQ</a></td><td>
Determines of a number can be parsed in hexadecimal (quick version, does not accept &H or 0x, use IsHex() to parse those strings).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_IsNumber">IsNumber</a></td><td>
Determines if something really is a number. Supports C-style hex strings.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_JustNumbers">JustNumbers</a></td><td>
Returns a string suitable for parsing by Val() or <a href="M_DataTools_Strings_TextTools_FVal">FVal(String)</a>. The default behavior processes the string exactly as the Val function looks at it, but it is customizable.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_NoComment">NoComment</a></td><td>
Removes comments from a line of text.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_NoNullLines">NoNullLines</a></td><td>
Removes all blank lines from a string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_NoSpace">NoSpace(String)</a></td><td>
Removes all spaces from a string using default modifiers.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_NoSpace_1">NoSpace(String, TextTools.NoSpaceModifiers)</a></td><td>
Remove all spaces from a string and alters the output results according to NoSpaceModifiers</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_OneSpace">OneSpace</a></td><td>
Reduces extraneous spacing, and ensures only one space exists at any given place.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_PadHex">PadHex</a></td><td>
Return a padded hexadecimal value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_ParsePoint">ParsePoint</a></td><td>
Parses a point back from Point.ToString()</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_ParsePointF">ParsePointF</a></td><td>
Parses a point back from PointF.ToString()</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_PrintFriendlySize">PrintFriendlySize</a></td><td>
Prints a number value as a friendly byte size in TiB, GiB, MiB, KiB or B.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_PrintFriendlySpeed">PrintFriendlySpeed</a></td><td>
Prints a number value as a friendly byte speed in TiB, GiB, MiB, KiB or B.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_QuoteFromHere">QuoteFromHere</a></td><td>
Function to retrieve a quote from a string of data. The quote character must be: exactly one before, exactly at, or anywhere after the location specified by 'Pos'. Text outside of the first quoted string is discarded.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_RemoveNulls">RemoveNulls</a></td><td>
Clear all null characters from a string</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_SearchReplace">SearchReplace</a></td><td>
Replaces all instances of the Search string with the Replace string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_SeparateCamel">SeparateCamel</a></td><td>
Space out a camel-cased string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_SpaceOperators">SpaceOperators</a></td><td>
Space out operators in preparation for mathematical parsing.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_Stream">Stream</a></td><td>
Concats all strings in a string array into one string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_StripChars">StripChars</a></td><td>
Exclude a set of characters from a string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_StrTok">StrTok</a></td><td>
String Token Function (works like in C/C++). Note: not thread-safe when used with SyncTok. Enclose in a class to make thread-safe.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_TextBetween">TextBetween</a></td><td>
Finds and returns the first occurrence of text between startString and stopString</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_TextEscapeCSV">TextEscapeCSV</a></td><td>
Escape text for use in a CSV file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_TextEscapeJson">TextEscapeJson</a></td><td>
Escape text for use in a Json file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_TightenText">TightenText</a></td><td>
Tightens up a text string by removing extra "stuff" for parsing (possibly in a lexer).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_TitleCase">TitleCase</a></td><td>
Convert spaced or underscored lines to camel case.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_TrimWSpace">TrimWSpace</a></td><td>
Trims internal white-space characters inside of a string to a single space.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_Unquote">Unquote</a></td><td>
Removes surrounding quotes from a single quoted expression.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_UrlDecode">UrlDecode</a></td><td>
Decode a string from a URL.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_UrlEncode">UrlEncode</a></td><td>
Encode a string for passing in a URL.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_Words">Words</a></td><td>
Returns all words in a string as an array of strings.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Strings_TextTools_Wrap">Wrap</a></td><td>
Wrap the input text by the given columns.</td></tr></table>&nbsp;
<a href="#texttools-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DataTools_Strings_TextTools_AlphaChars">AlphaChars</a></td><td>
All canonical letters.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DataTools_Strings_TextTools_AlphaNumericChars">AlphaNumericChars</a></td><td>
All canonical letters and numbers.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DataTools_Strings_TextTools_MathChars">MathChars</a></td><td>
All allowed mathematical characters.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DataTools_Strings_TextTools_NonAlphas">NonAlphas</a></td><td>
All standard non-alphanumeric characters.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DataTools_Strings_TextTools_UrlAllowedChars">UrlAllowedChars</a></td><td>
Characters allowed in a url.</td></tr></table>&nbsp;
<a href="#texttools-class">Back to Top</a>

## Remarks


## See Also


#### Reference
<a href="N_DataTools_Strings">DataTools.Strings Namespace</a><br />