# IconImage Class
 

Represents an entire icon image file.  This class has the ability to read **and** create icons.  Add any appropriately-sized image to the Entries collection of a new, empty instance of the IconImage class, and then save the file as a new icon. 


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />&nbsp;&nbsp;DataTools.Interop.Desktop.IconImage<br />
**Namespace:**&nbsp;<a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public class IconImage
```

**VB**<br />
``` VB
Public Class IconImage
```

The IconImage type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Desktop_IconImage__ctor">IconImage()</a></td><td>
Initializes a new instance of the IconImage class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Desktop_IconImage__ctor_1">IconImage(Byte[])</a></td><td>
Create a new instance of this object from the byte array</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Desktop_IconImage__ctor_2">IconImage(IntPtr)</a></td><td>
Create a new instance of this object from a memory pointer</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Desktop_IconImage__ctor_4">IconImage(String)</a></td><td>
Create a new instance of this object from the specified file</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Desktop_IconImage__ctor_3">IconImage(Stream, Boolean)</a></td><td>
Create a new instance of this object from a stream</td></tr></table>&nbsp;
<a href="#iconimage-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Desktop_IconImage_Entries">Entries</a></td><td>
Retrieves a list of icon images stored in the icon file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Desktop_IconImage_FileName">FileName</a></td><td>
Gets or sets the filename of the icon file.</td></tr></table>&nbsp;
<a href="#iconimage-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Desktop_IconImage_FindIcon">FindIcon</a></td><td>
Finds an icon by standard size.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Desktop_IconImage_LoadIcon">LoadIcon()</a></td><td>
Loads the icon from the file specified in the Filename property.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Desktop_IconImage_LoadIcon_1">LoadIcon(Byte[])</a></td><td>
Loads an icon from a byte array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Desktop_IconImage_LoadIcon_2">LoadIcon(IntPtr)</a></td><td>
Loads an icon from a memory pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Desktop_IconImage_LoadIcon_4">LoadIcon(String)</a></td><td>
Loads an icon from the specified file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Desktop_IconImage_LoadIcon_3">LoadIcon(Stream, Boolean)</a></td><td>
Loads an icon from a stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Desktop_IconImage_LoadIcon_5">LoadIcon(String, Boolean)</a></td><td>
Loads an icon from a file using an OpenFileDialog.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Desktop_IconImage_SaveIcon">SaveIcon()</a></td><td>
Save the icon to the filename specified in the Filename property.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Desktop_IconImage_SaveIcon_1">SaveIcon(Stream)</a></td><td>
Saves an icon to the specified stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Desktop_IconImage_SaveIcon_2">SaveIcon(String)</a></td><td>
Saves the icon to the specified file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Desktop_IconImage_SaveIcon_3">SaveIcon(String, Boolean)</a></td><td>
Saves an icon to the specified file with a SaveFileDialog.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#iconimage-class">Back to Top</a>

## Remarks


## See Also


#### Reference
<a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop Namespace</a><br />