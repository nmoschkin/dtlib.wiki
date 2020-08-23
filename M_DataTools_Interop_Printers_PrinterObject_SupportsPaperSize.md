# PrinterObject.SupportsPaperSize Method 
 

Gets a value indicating that this printer supports this particular paper size.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Printers">DataTools.Interop.Printers</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public bool SupportsPaperSize(
	Size size,
	bool sizeMetric = false,
	bool exactOrientation = false
)
```

**VB**<br />
``` VB
Public Function SupportsPaperSize ( 
	size As Size,
	Optional sizeMetric As Boolean = false,
	Optional exactOrientation As Boolean = false
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>size</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.windows.size" target="_blank">System.Windows.Size</a><br />The System.Windows.Size structure to compare.</dd><dt>sizeMetric (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />True if the given size is in millimeters.</dd><dt>exactOrientation (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />True to not compare rotated sizes.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">Boolean</a><br />True if all conditions are met and a size match is found.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Printers_PrinterObject">PrinterObject Class</a><br /><a href="N_DataTools_Interop_Printers">DataTools.Interop.Printers Namespace</a><br />