# NativeMenuItem Class
 

\[Missing <summary> documentation for "T:DataTools.Interop.Native.Menu.NativeMenuItem"\]


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />&nbsp;&nbsp;DataTools.Interop.Native.Menu.NativeMenuItem<br />
**Namespace:**&nbsp;<a href="N_DataTools_Interop_Native_Menu">DataTools.Interop.Native.Menu</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public class NativeMenuItem
```

**VB**<br />
``` VB
Public Class NativeMenuItem
```

The NativeMenuItem type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Native_Menu_NativeMenuItem__ctor">NativeMenuItem</a></td><td>
Initialize the item to a pre-existing native menu item. Use NativeMenuItemCollection.Add to create a new item.</td></tr></table>&nbsp;
<a href="#nativemenuitem-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Native_Menu_NativeMenuItem_Bitmap">Bitmap</a></td><td>
Dynamically get or set the bitmap for the item.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Native_Menu_NativeMenuItem_Data">Data</a></td><td>
Gets or sets the item data, in bytes. It is assumed that the data in question will have a size descriptor preamble in memory of type Integer (32 bit signed ordinal). The preamble is not returned, and a size-containing preamble should not be set when the value is set to a byte array.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Native_Menu_NativeMenuItem_hBitmap">hBitmap</a></td><td>
Set the.DangerousGetHandle to the item bitmap, directly, without a GDI+ Bitmap object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Native_Menu_NativeMenuItem_Icon">Icon</a></td><td>
Convert an icon into a bitmap and set it into the menu.</td></tr></table>&nbsp;
<a href="#nativemenuitem-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#nativemenuitem-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DataTools_Interop_Native_Menu">DataTools.Interop.Native.Menu Namespace</a><br />