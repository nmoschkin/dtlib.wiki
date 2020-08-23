# FontCollection.GetFonts Method 
 

Gets a collection of fonts based on the specified criteria.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static FontCollection GetFonts(
	FontFamilies families = FontFamilies.DontCare,
	FontPitch pitch = FontPitch.Default,
	FontCharSet charset = FontCharSet.Default,
	FontWeight weight = FontWeight.DontCare,
	Object Script = null,
	Object Style = null
)
```

**VB**<br />
``` VB
Public Shared Function GetFonts ( 
	Optional families As FontFamilies = FontFamilies.DontCare,
	Optional pitch As FontPitch = FontPitch.Default,
	Optional charset As FontCharSet = FontCharSet.Default,
	Optional weight As FontWeight = FontWeight.DontCare,
	Optional Script As Object = Nothing,
	Optional Style As Object = Nothing
) As FontCollection
```


#### Parameters
&nbsp;<dl><dt>families (Optional)</dt><dd>Type: FontFamilies<br />Bit Field representing which font families to retrieve.</dd><dt>pitch (Optional)</dt><dd>Type: FontPitch<br />Specify the desired pitch.</dd><dt>charset (Optional)</dt><dd>Type: FontCharSet<br />Specify the desired character set.</dd><dt>weight (Optional)</dt><dd>Type: FontWeight<br />Specify the desired weight.</dd><dt>Script (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />Specify the desired script(s) (this can be a String or an array of Strings).</dd><dt>Style (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />Specify the desired style(s) (this can be a String or an array of Strings).</dd></dl>

#### Return Value
Type: <a href="T_DataTools_Interop_Desktop_FontCollection">FontCollection</a><br />

## See Also


#### Reference
<a href="T_DataTools_Interop_Desktop_FontCollection">FontCollection Class</a><br /><a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop Namespace</a><br />