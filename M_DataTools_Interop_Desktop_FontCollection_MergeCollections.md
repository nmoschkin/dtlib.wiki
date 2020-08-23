# FontCollection.MergeCollections Method 
 

Merges two font collections, returning a new collection object.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static FontCollection MergeCollections(
	FontCollection col1,
	FontCollection col2,
	string SortProperty = "Name",
	SortOrder SortOrder = SortOrder.Ascending
)
```

**VB**<br />
``` VB
Public Shared Function MergeCollections ( 
	col1 As FontCollection,
	col2 As FontCollection,
	Optional SortProperty As String = "Name",
	Optional SortOrder As SortOrder = SortOrder.Ascending
) As FontCollection
```


#### Parameters
&nbsp;<dl><dt>col1</dt><dd>Type: <a href="T_DataTools_Interop_Desktop_FontCollection">DataTools.Interop.Desktop.FontCollection</a><br />The first font collection.</dd><dt>col2</dt><dd>Type: <a href="T_DataTools_Interop_Desktop_FontCollection">DataTools.Interop.Desktop.FontCollection</a><br />The second font collection.</dd><dt>SortProperty (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />\[Missing <param name="SortProperty"/> documentation for "M:DataTools.Interop.Desktop.FontCollection.MergeCollections(DataTools.Interop.Desktop.FontCollection,DataTools.Interop.Desktop.FontCollection,System.String,DataTools.Strings.TextTools.SortOrder)"\]</dd><dt>SortOrder (Optional)</dt><dd>Type: SortOrder<br />Optionally specify ascending or descending order.</dd></dl>

#### Return Value
Type: <a href="T_DataTools_Interop_Desktop_FontCollection">FontCollection</a><br />

## See Also


#### Reference
<a href="T_DataTools_Interop_Desktop_FontCollection">FontCollection Class</a><br /><a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop Namespace</a><br />