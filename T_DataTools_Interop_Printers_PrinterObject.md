# PrinterObject Class
 

Encapsulates a printer queue on the system.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="https://docs.microsoft.com/dotnet/api/system.runtime.constrainedexecution.criticalfinalizerobject" target="_blank">System.Runtime.ConstrainedExecution.CriticalFinalizerObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;DataTools.Interop.Printers.PrinterObject<br />
**Namespace:**&nbsp;<a href="N_DataTools_Interop_Printers">DataTools.Interop.Printers</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public class PrinterObject : CriticalFinalizerObject, 
	IDisposable, IEquatable<PrinterObject>
```

**VB**<br />
``` VB
Public Class PrinterObject
	Inherits CriticalFinalizerObject
	Implements IDisposable, IEquatable(Of PrinterObject)
```

The PrinterObject type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_PrinterObject_Attributes">Attributes</a></td><td>
gets or sets the printer's attributes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_PrinterObject_AveragePPM">AveragePPM</a></td><td>
This printer's average pages per minute.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_PrinterObject_cJobs">cJobs</a></td><td>
The number of printer jobs in this printer's queue.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_PrinterObject_Comment">Comment</a></td><td>
Gets a brief desecription of the printer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_PrinterObject_Datatype">Datatype</a></td><td>
Gets or sets a string that specifies the data type used to record the print job.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_DataTools_Interop_Printers_PrinterObject_DefaultPrinterName">DefaultPrinterName</a></td><td>
Returns the name of the default printer</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_PrinterObject_DefaultPriority">DefaultPriority</a></td><td>
The default priority value assigned to each print job.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_PrinterObject_DevMode">DevMode</a></td><td>
Gets the device mode object that reports on and controls further aspect of the printer's current configuration.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_PrinterObject_DriverName">DriverName</a></td><td>
Returns the name of the printer driver.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_PrinterObject_HighestResolution">HighestResolution</a></td><td>
Reports the highest resolution that this printer is capable of printing in.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_PrinterObject_IsColorPrinter">IsColorPrinter</a></td><td>
Returns true if the printer is capable of color.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_PrinterObject_IsDefault">IsDefault</a></td><td>
Returns true if this printer is the Windows system default printer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_PrinterObject_LandscapeRotation">LandscapeRotation</a></td><td>
Returns the relationship between portrait and landscape orientations for a device, <br /> in terms of the number of degrees that portrait orientation is rotated counterclockwise <br /> to produce landscape orientation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_PrinterObject_LiveUpdateStatus">LiveUpdateStatus</a></td><td>
Gets or sets a value indicating that the status will be updated live, every time it is retrieved.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_PrinterObject_Location">Location</a></td><td>
Gets a string that specifies the physical location of the printer (for example, "Bldg. 38, Room 1164").</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_PrinterObject_PaperSizes">PaperSizes</a></td><td>
Gets a list of all paper sizes supported by this printer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_PrinterObject_Parameters">Parameters</a></td><td>
Gets or sets a string that specifies the default print-processor parameters.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_PrinterObject_PortName">PortName</a></td><td>
Gets the port name of the printer. This could be a standard port, or a special port name. <br /> If a printer is connected to more than one port, the names of each port must be separated by commas (for example, "LPT1:,LPT2:,LPT3:").</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_PrinterObject_PrinterName">PrinterName</a></td><td>
Gets the name of the printer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_PrinterObject_PrinterTrays">PrinterTrays</a></td><td>
Returns a list of all of the available trays this printer serves from.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_PrinterObject_PrintProcessor">PrintProcessor</a></td><td>
Gets or sets a string that specifies the name of the print processor used by the printer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_PrinterObject_Priority">Priority</a></td><td>
A priority value that the spooler uses to route print jobs.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_PrinterObject_Resolutions">Resolutions</a></td><td>
Gets a list of all supported resolutions.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_PrinterObject_SecurityDescriptor">SecurityDescriptor</a></td><td>
Pointer to a SECURITY_DESCRIPTOR structure containing the ACL info.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_PrinterObject_SepFile">SepFile</a></td><td>
Gets or sets a string that specifies the name of the file used to create the separator page. This page is used to separate print jobs sent to the printer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_PrinterObject_ServerName">ServerName</a></td><td>
Gets the server name of this printer. If this string is null, the printer is served locally.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_PrinterObject_ShareName">ShareName</a></td><td>
Gets the share name of the printer. If this printer is not shared, this value is null.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_PrinterObject_StartTime">StartTime</a></td><td>
The earliest time of day the printer will start taking print jobs for the day.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_PrinterObject_Status">Status</a></td><td>
Gets the current printer status.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_PrinterObject_UntilTime">UntilTime</a></td><td>
The time of day that the printer stops taking jobs for the day.</td></tr></table>&nbsp;
<a href="#printerobject-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Printers_PrinterObject_Dispose">Dispose</a></td><td>
Releases all resources used by the PrinterObject</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Printers_PrinterObject_GetDefaultPrinter">GetDefaultPrinter</a></td><td>
Returns the default printer for the system.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Printers_PrinterObject_GetPrintableArea">GetPrintableArea</a></td><td>
Get the printable area of the page</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Printers_PrinterObject_GetPrinterInfoObject">GetPrinterInfoObject</a></td><td>
Get PrinterObject by name</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Printers_PrinterObject_SelectPrinter">SelectPrinter</a></td><td>
Select a printer into this object by printer name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Printers_PrinterObject_SupportsPaperSize">SupportsPaperSize</a></td><td>
Gets a value indicating that this printer supports this particular paper size.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Printers_PrinterObject_UpdateStatus">UpdateStatus</a></td><td>
Updates the printer's current status.</td></tr></table>&nbsp;
<a href="#printerobject-class">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Printers_PrinterObject_op_Explicit">Explicit(String to PrinterObject)</a></td><td>
Explicitly cast string to PrinterObject</td></tr></table>&nbsp;
<a href="#printerobject-class">Back to Top</a>

## Remarks


## See Also


#### Reference
<a href="N_DataTools_Interop_Printers">DataTools.Interop.Printers Namespace</a><br />