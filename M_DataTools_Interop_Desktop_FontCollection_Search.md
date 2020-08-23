# FontCollection.Search Method 
 

Search for fonts whose names contain the specified string.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public FontCollection Search(
	string pattern,
	bool caseSensitive = false,
	FontSearchOptions searchOptions = FontSearchOptions.Contains
)
```

**VB**<br />
``` VB
Public Function Search ( 
	pattern As String,
	Optional caseSensitive As Boolean = false,
	Optional searchOptions As FontSearchOptions = FontSearchOptions.Contains
) As FontCollection
```


#### Parameters
&nbsp;<dl><dt>pattern</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />String to look for.</dd><dt>caseSensitive (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Specifies whether the search is case-sensitive.</dd><dt>searchOptions (Optional)</dt><dd>Type: FontSearchOptions<br />\[Missing <param name="searchOptions"/> documentation for "M:DataTools.Interop.Desktop.FontCollection.Search(System.String,System.Boolean,DataTools.Interop.Desktop.FontCollection.FontSearchOptions)"\]</dd></dl>

#### Return Value
Type: <a href="T_DataTools_Interop_Desktop_FontCollection">FontCollection</a><br />

## See Also


#### Reference
<a href="T_DataTools_Interop_Desktop_FontCollection">FontCollection Class</a><br /><a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop Namespace</a><br />