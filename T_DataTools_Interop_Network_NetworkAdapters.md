# NetworkAdapters Class
 

Managed wrapper collection for all adapters.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />&nbsp;&nbsp;DataTools.Interop.Network.NetworkAdapters<br />
**Namespace:**&nbsp;<a href="N_DataTools_Interop_Network">DataTools.Interop.Network</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
[BrowsableAttribute(true)]
public class NetworkAdapters : ICollection<IP_ADAPTER_ADDRESSES>, 
	IDisposable
```

**VB**<br />
``` VB
<BrowsableAttribute(true)>
Public Class NetworkAdapters
	Implements ICollection(Of IP_ADAPTER_ADDRESSES), IDisposable
```

The NetworkAdapters type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Network_NetworkAdapters__ctor">NetworkAdapters</a></td><td>
Initializes a new instance of the NetworkAdapters class</td></tr></table>&nbsp;
<a href="#networkadapters-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Network_NetworkAdapters_Adapters">Adapters</a></td><td>
Returns an array of <a href="T_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES">IP_ADAPTER_ADDRESSES</a> structures</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Network_NetworkAdapters_Item">Item</a></td><td>
Returns the <a href="T_DataTools_Interop_Network_IP_ADAPTER_ADDRESSES">IP_ADAPTER_ADDRESSES</a> structure at the specified index</td></tr></table>&nbsp;
<a href="#networkadapters-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Network_NetworkAdapters_Dispose">Dispose()</a></td><td>
Releases all resources used by the NetworkAdapters</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DataTools_Interop_Network_NetworkAdapters_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the NetworkAdapters and optionally releases the managed resources</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Network_NetworkAdapters_Refresh">Refresh</a></td><td>
Refresh the list by calling <a href="M_DataTools_Interop_DevEnumPublic_EnumerateNetworkDevices">EnumerateNetworkDevices()</a></td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#networkadapters-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DataTools_Interop_Network">DataTools.Interop.Network Namespace</a><br />