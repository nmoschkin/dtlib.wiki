# Utility.SizeOfAll Method 
 

Retrieves the combined total file size for every file match string in an array.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Native">DataTools.Interop.Native</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static long SizeOfAll(
	string[] FileNames
)
```

**VB**<br />
``` VB
Public Shared Function SizeOfAll ( 
	FileNames As String()
) As Long
```


#### Parameters
&nbsp;<dl><dt>FileNames</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a>[]<br />Array of filenames or filename search patterns (wildcards).</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.int64" target="_blank">Int64</a><br />Total combined size of all discovered files.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Native_Utility">Utility Class</a><br /><a href="N_DataTools_Interop_Native">DataTools.Interop.Native Namespace</a><br />