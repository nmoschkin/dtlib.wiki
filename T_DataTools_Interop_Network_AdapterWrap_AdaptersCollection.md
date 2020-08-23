# AdapterWrap.AdaptersCollection Class
 

A managed observable collection wrapper of NetworkAdapter wrapper objects. This collection wraps the Windows Network Interface Api. All objects are thin wrappers around the original unmanaged memory objects.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />&nbsp;&nbsp;DataTools.Interop.Network.AdapterWrap.AdaptersCollection<br />
**Namespace:**&nbsp;<a href="N_DataTools_Interop_Network">DataTools.Interop.Network</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
[SecurityCriticalAttribute]
public class AdaptersCollection : IDisposable
```

**VB**<br />
``` VB
<SecurityCriticalAttribute>
Public Class AdaptersCollection
	Implements IDisposable
```

The AdapterWrap.AdaptersCollection type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Network_AdapterWrap_AdaptersCollection__ctor">AdapterWrap.AdaptersCollection</a></td><td>
Initializes a new instance of the AdapterWrap.AdaptersCollection class</td></tr></table>&nbsp;
<a href="#adapterwrap.adapterscollection-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Network_AdapterWrap_AdaptersCollection_Dispose">Dispose()</a></td><td>
Releases all resources used by the AdapterWrap.AdaptersCollection</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DataTools_Interop_Network_AdapterWrap_AdaptersCollection_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the AdapterWrap.AdaptersCollection and optionally releases the managed resources</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#adapterwrap.adapterscollection-class">Back to Top</a>

## Remarks
The array memory is allocated as one very long block by the GetAdapters function. We keep it in this collection and the members in the unmanaged memory source serve as the backbone for the collection of NetworkAdapter objects. For this reason, the NetworkAdapter object cannot be created publically, as the AdaptersCollection object is managing a single block of unmanaged memory for the entire collection. Therefore, there can be no singleton instances of the NetworkAdapter object. We will use Finalize() to free this (rather large) resource when this class is destroyed.

## See Also


#### Reference
<a href="N_DataTools_Interop_Network">DataTools.Interop.Network Namespace</a><br />