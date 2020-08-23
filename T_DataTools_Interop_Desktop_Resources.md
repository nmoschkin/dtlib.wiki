# Resources Class
 

Tools for retrieving system and individual EXE/DLL resources, and converting resources to WPF format.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />&nbsp;&nbsp;DataTools.Interop.Desktop.Resources<br />
**Namespace:**&nbsp;<a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public sealed class Resources
```

**VB**<br />
``` VB
Public NotInheritable Class Resources
```

The Resources type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Desktop_Resources_DIBFromIcon">DIBFromIcon</a></td><td>
Create a Device Independent Bitmap from an icon.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Desktop_Resources_EnumResources">EnumResources</a></td><td>
Enumerate the resource directory of all of the resources of the given type in the specified module.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Desktop_Resources_GetFileIcon">GetFileIcon</a></td><td>
Retrieves the icon for the file from the shell system image list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Desktop_Resources_GetFileIconFromIndex">GetFileIconFromIndex</a></td><td>
Retrieves a file icon from its index in the system image list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Desktop_Resources_GetFileIconIndex">GetFileIconIndex</a></td><td>
Gets the system imagelist cache index for the icon for the shell item pointed to by lpFilename</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Desktop_Resources_GetFileIconWPF">GetFileIconWPF</a></td><td>
Retrieves the icon for the file from the shell system image list as WPF <a href="https://docs.microsoft.com/dotnet/api/system.windows.media.imaging.bitmapsource" target="_blank">BitmapSource</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Desktop_Resources_GetItemIcon">GetItemIcon</a></td><td>
Retrieves the icon for the specified shell item handle.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Desktop_Resources_GetItemIconIndex">GetItemIconIndex</a></td><td>
Gets the system imagelist cache index for the icon for the shell item pointed to by lpItemID</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Desktop_Resources_GetLibraryBitmap">GetLibraryBitmap</a></td><td>
Retrieves a Bitmap resource from a library.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Desktop_Resources_GetLibraryIconCount">GetLibraryIconCount</a></td><td>
Gets the number of icon resources in a specified file or library.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Desktop_Resources_GetSystemImageList">GetSystemImageList</a></td><td>
Retrieves a pointer to a system image list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Desktop_Resources_GrayIcon">GrayIcon</a></td><td>
Gray out an icon.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Desktop_Resources_HiliteIcon">HiliteIcon</a></td><td>
Highlight the specified icon with the specified color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Desktop_Resources_IconToTransparentBitmap">IconToTransparentBitmap</a></td><td>
Converts a 32 bit icon into a 32 bit Argb transparent bitmap.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Desktop_Resources_IsIntResource">IsIntResource</a></td><td>
Returns true if the given pointer is an INTRESOURCE identifier.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Desktop_Resources_LoadAllLibraryIcons">LoadAllLibraryIcons</a></td><td>
Loads all icons from a specified file. Returns an observable collection of LibraryIcon.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Desktop_Resources_LoadLibraryIcon">LoadLibraryIcon(String, StandardIcons, Resources.LoadLibraryExFlags, Resources.ResCol)</a></td><td>
Loads an icon resource from a file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Desktop_Resources_LoadLibraryIcon_1">LoadLibraryIcon(String, Int32, StandardIcons, Resources.LoadLibraryExFlags, Resources.ResCol)</a></td><td>
Loads an icon resource from a file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Desktop_Resources_LoadLibraryIcon_2">LoadLibraryIcon(String, String, StandardIcons, Resources.LoadLibraryExFlags, Resources.ResCol)</a></td><td>
Loads an icon resource from a file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Desktop_Resources_LoadStringResource">LoadStringResource(String, Resources.LoadLibraryExFlags, Boolean, Int32)</a></td><td>
Loads a string resource from the given library at the specified resource identifier location.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Desktop_Resources_LoadStringResource_1">LoadStringResource(String, Int32, Resources.LoadLibraryExFlags, Boolean, Int32)</a></td><td>
Loads a string resource from the given library at the specified resource identifier location.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Desktop_Resources_MakeBitmapFromWPF">MakeBitmapFromWPF</a></td><td>
Creates a System.Drawing.Bitmap image from a WPF source.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Desktop_Resources_MakeDIBSection">MakeDIBSection</a></td><td>
Create a writable device-independent bitmap from the specified image.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Desktop_Resources_MakeWPFImage">MakeWPFImage(Bitmap, IntPtr, Double, Double, Boolean)</a></td><td>
Creates a WPF BitmapSource from a Bitmap.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Desktop_Resources_MakeWPFImage_1">MakeWPFImage(Icon, IntPtr, Double, Double, Boolean)</a></td><td>
Creates a WPF BitmapSource from a Bitmap.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Desktop_Resources_ParseResourceFilename">ParseResourceFilename</a></td><td>
Parses a resource filename and attempts to distill a valid absolute file path and optional resource identifier from the input string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#resources-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop Namespace</a><br />