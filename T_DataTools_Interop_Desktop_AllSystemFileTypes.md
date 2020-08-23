# AllSystemFileTypes Class
 

Reprents a list of all registered file types on the system, and their handlers.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />&nbsp;&nbsp;DataTools.Interop.Desktop.AllSystemFileTypes<br />
**Namespace:**&nbsp;<a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public sealed class AllSystemFileTypes : IDisposable, 
	INotifyPropertyChanged
```

**VB**<br />
``` VB
Public NotInheritable Class AllSystemFileTypes
	Implements IDisposable, INotifyPropertyChanged
```

The AllSystemFileTypes type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Desktop_AllSystemFileTypes__ctor">AllSystemFileTypes</a></td><td>
Initializes a new instance of the AllSystemFileTypes class</td></tr></table>&nbsp;
<a href="#allsystemfiletypes-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Desktop_AllSystemFileTypes_FileTypes">FileTypes</a></td><td>
Retrieves the collection of SystemFileType objects.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Desktop_AllSystemFileTypes_IconSize">IconSize</a></td><td>
Sets the uniform standard size for all icons and images in this object graph.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Desktop_AllSystemFileTypes_UICollection">UICollection</a></td><td>
Retrieves the collection of UIHandler objects.</td></tr></table>&nbsp;
<a href="#allsystemfiletypes-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Desktop_AllSystemFileTypes_Dispose">Dispose</a></td><td>
Releases all resources used by the AllSystemFileTypes</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Desktop_AllSystemFileTypes_HandlerFromAssocHandler">HandlerFromAssocHandler</a></td><td>
Retrieves a UIHandler object base on the IAssocHandler from a cache or creates and returns a new one if it does not already exist.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Desktop_AllSystemFileTypes_Populate">Populate</a></td><td>
Builds the system file type cache.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#allsystemfiletypes-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop Namespace</a><br />