# PrinterObject.GetPrintableArea Method 
 

Get the printable area of the page

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Printers">DataTools.Interop.Printers</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static UniRect GetPrintableArea(
	PrinterObject printer,
	SystemPaperType paper,
	UniSize resolution,
	int orientation = 0
)
```

**VB**<br />
``` VB
Public Shared Function GetPrintableArea ( 
	printer As PrinterObject,
	paper As SystemPaperType,
	resolution As UniSize,
	Optional orientation As Integer = 0
) As UniRect
```


#### Parameters
&nbsp;<dl><dt>printer</dt><dd>Type: <a href="T_DataTools_Interop_Printers_PrinterObject">DataTools.Interop.Printers.PrinterObject</a><br />The printer</dd><dt>paper</dt><dd>Type: <a href="T_DataTools_Interop_Printers_SystemPaperType">DataTools.Interop.Printers.SystemPaperType</a><br />Paper type</dd><dt>resolution</dt><dd>Type: UniSize<br />Resolution</dd><dt>orientation (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />Orientation</dd></dl>

#### Return Value
Type: UniRect<br />

## See Also


#### Reference
<a href="T_DataTools_Interop_Printers_PrinterObject">PrinterObject Class</a><br /><a href="N_DataTools_Interop_Printers">DataTools.Interop.Printers Namespace</a><br />