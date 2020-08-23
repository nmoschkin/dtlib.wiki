# Resources.EnumResources Method 
 

Enumerate the resource directory of all of the resources of the given type in the specified module.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static Resources.ResCol EnumResources(
	IntPtr hmod,
	IntPtr restype
)
```

**VB**<br />
``` VB
Public Shared Function EnumResources ( 
	hmod As IntPtr,
	restype As IntPtr
) As Resources.ResCol
```


#### Parameters
&nbsp;<dl><dt>hmod</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />Handle to a valid, open module from which to retrieve the resource directory.</dd><dt>restype</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />The resource type.</dd></dl>

#### Return Value
Type: <a href="T_DataTools_Interop_Desktop_Resources_ResCol">Resources.ResCol</a><br />An array of MemPtr structures.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Desktop_Resources">Resources Class</a><br /><a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop Namespace</a><br />