# SystemPaperType Class
 

Encapsulates a system paper type


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />&nbsp;&nbsp;DataTools.Interop.Printers.SystemPaperType<br />
**Namespace:**&nbsp;<a href="N_DataTools_Interop_Printers">DataTools.Interop.Printers</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public class SystemPaperType : IEquatable<SystemPaperType>, 
	IPaperType
```

**VB**<br />
``` VB
Public Class SystemPaperType
	Implements IEquatable(Of SystemPaperType), IPaperType
```

The SystemPaperType type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_SystemPaperType_Code">Code</a></td><td>
The Windows paper type code.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_SystemPaperType_Description">Description</a></td><td>
Returns a description of the paper.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_SystemPaperType_IsEnvelope">IsEnvelope</a></td><td>
Returns true if this paper type is an envelope.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_SystemPaperType_IsLandscape">IsLandscape</a></td><td>
Returns true if it is transverse or envelope paper.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_SystemPaperType_IsMetric">IsMetric</a></td><td>
Returns the IPaperType IsMetric value. If this value is true, millimeters are used instead of inches to measure the paper.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_SystemPaperType_IsPostcard">IsPostcard</a></td><td>
True if this is a postcard layout.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_SystemPaperType_IsRotated">IsRotated</a></td><td>
Returns true for rotated layout.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_SystemPaperType_IsTransverse">IsTransverse</a></td><td>
True for transverse/landscape.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_SystemPaperType_Name">Name</a></td><td>
The name of the paper type.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_SystemPaperType_Nationality">Nationality</a></td><td>
Returns the (apparent) national or international origin of the paper size.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_SystemPaperType_Size">Size</a></td><td>
Returns the IPaperType size, which is different according to the IPaperType.IsMetric value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_SystemPaperType_SizeInches">SizeInches</a></td><td>
The size of the paper, in inches.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Printers_SystemPaperType_SizeMillimeters">SizeMillimeters</a></td><td>
The size of the paper, in millimeters.</td></tr></table>&nbsp;
<a href="#systempapertype-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Printers_SystemPaperType_Equals_2">Equals(Object)</a></td><td>
Equals
 (Overrides <a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Printers_SystemPaperType_Equals">Equals(IPaperType)</a></td><td>
Equals</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Printers_SystemPaperType_Equals_1">Equals(SystemPaperType)</a></td><td>
Equals</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Printers_SystemPaperType_InchesToMillimeters">InchesToMillimeters</a></td><td>
Convert inches to millimeters</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Printers_SystemPaperType_MillimetersToInches">MillimetersToInches</a></td><td>
Convert millimeters to inches</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Printers_SystemPaperType_ToString">ToString</a></td><td>
Returns the <a href="P_DataTools_Interop_Printers_SystemPaperType_Description">Description</a> property.
 (Overrides <a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#systempapertype-class">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Printers_SystemPaperType_op_Explicit_3">Explicit(Int32 to SystemPaperType)</a></td><td>
Explicit cast to SystemPaperType</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Printers_SystemPaperType_op_Explicit_4">Explicit(String to SystemPaperType)</a></td><td>
Explicit cast to SystemPaperType</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Printers_SystemPaperType_op_Explicit_5">Explicit(UInt32 to SystemPaperType)</a></td><td>
Explicit cast to SystemPaperType</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Printers_SystemPaperType_op_Explicit">Explicit(SystemPaperType to String)</a></td><td>
Explicit cast to <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a></td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Printers_SystemPaperType_op_Explicit_1">Explicit(SystemPaperType to Int32)</a></td><td>
Explicit cast to integer</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Printers_SystemPaperType_op_Explicit_2">Explicit(SystemPaperType to UInt32)</a></td><td>
Explicit cast to unsigned integer</td></tr></table>&nbsp;
<a href="#systempapertype-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DataTools_Interop_Printers">DataTools.Interop.Printers Namespace</a><br />