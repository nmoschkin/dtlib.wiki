# PropVariant Class
 

Represents the OLE struct PROPVARIANT. This class is intended for internal use only.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />&nbsp;&nbsp;DataTools.Interop.Native.PropVariant<br />
**Namespace:**&nbsp;<a href="N_DataTools_Interop_Native">DataTools.Interop.Native</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
[StructLayoutAttribute(LayoutKind.Explicit, CharSet = CharSet.Ansi)]
public sealed class PropVariant : IDisposable
```

**VB**<br />
``` VB
<StructLayoutAttribute(LayoutKind.Explicit, CharSet := CharSet.Ansi)>
Public NotInheritable Class PropVariant
	Implements IDisposable
```

The PropVariant type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Native_PropVariant__ctor">PropVariant()</a></td><td>
Default constrcutor</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Native_PropVariant__ctor_1">PropVariant(Boolean)</a></td><td>
Set a bool value</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Native_PropVariant__ctor_2">PropVariant(Boolean[])</a></td><td>
Set a bool vector</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Native_PropVariant__ctor_3">PropVariant(Byte)</a></td><td>
Set a byte value</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Native_PropVariant__ctor_4">PropVariant(DateTime)</a></td><td>
Set a DateTime value</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Native_PropVariant__ctor_5">PropVariant(DateTime[])</a></td><td>
Set a DateTime vector</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Native_PropVariant__ctor_6">PropVariant(Decimal)</a></td><td>
Set a decimal value</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Native_PropVariant__ctor_7">PropVariant(Decimal[])</a></td><td>
Create a PropVariant with a contained decimal array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Native_PropVariant__ctor_8">PropVariant(Double)</a></td><td>
Set a double</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Native_PropVariant__ctor_9">PropVariant(Double[])</a></td><td>
> Set a double vector</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Native_PropVariant__ctor_10">PropVariant(Int16)</a></td><td>
Set a short value</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Native_PropVariant__ctor_11">PropVariant(Int16[])</a></td><td>
Set a short vector</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Native_PropVariant__ctor_12">PropVariant(Int32)</a></td><td>
Set an int value</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Native_PropVariant__ctor_13">PropVariant(Int32[])</a></td><td>
Set an int vector</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Native_PropVariant__ctor_14">PropVariant(Int64)</a></td><td>
Set a long</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Native_PropVariant__ctor_15">PropVariant(Int64[])</a></td><td>
Set a long vector</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Native_PropVariant__ctor_16">PropVariant(SByte)</a></td><td>
Set a sbyte value</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Native_PropVariant__ctor_17">PropVariant(Single)</a></td><td>
Create a PropVariant containing a float type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Native_PropVariant__ctor_18">PropVariant(Single[])</a></td><td>
Creates a PropVariant containing a float[] array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Native_PropVariant__ctor_19">PropVariant(String)</a></td><td>
Set a string value</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Native_PropVariant__ctor_20">PropVariant(String[])</a></td><td>
Set a string vector</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Native_PropVariant__ctor_21">PropVariant(UInt16)</a></td><td>
Set an unsigned short value</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Native_PropVariant__ctor_22">PropVariant(UInt16[])</a></td><td>
Set a short vector</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Native_PropVariant__ctor_23">PropVariant(UInt32)</a></td><td>
Set an unsigned int value</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Native_PropVariant__ctor_24">PropVariant(UInt32[])</a></td><td>
Set an uint vector</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Native_PropVariant__ctor_25">PropVariant(UInt64)</a></td><td>
Set a ulong</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Native_PropVariant__ctor_26">PropVariant(UInt64[])</a></td><td>
Set a ulong vector</td></tr></table>&nbsp;
<a href="#propvariant-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Native_PropVariant_IsNullOrEmpty">IsNullOrEmpty</a></td><td>
Checks if this has an empty or null value</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Native_PropVariant_Value">Value</a></td><td>
Gets the variant value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Native_PropVariant_VarType">VarType</a></td><td>
Gets or sets the variant type.</td></tr></table>&nbsp;
<a href="#propvariant-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Native_PropVariant_Dispose">Dispose</a></td><td>
Disposes the object, calls the clear function.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Native_PropVariant_FromObject">FromObject</a></td><td>
Attempts to create a PropVariant by finding an appropriate constructor.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Native_PropVariant_ToString">ToString</a></td><td>
Provides an simple string representation of the contained data and type.
 (Overrides <a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#propvariant-class">Back to Top</a>

## Remarks
Originally sourced from http://blogs.msdn.com/adamroot/pages/interop-with-propvariants-in-net.aspx and modified to support additional types including vectors and ability to set values

## See Also


#### Reference
<a href="N_DataTools_Interop_Native">DataTools.Interop.Native Namespace</a><br />