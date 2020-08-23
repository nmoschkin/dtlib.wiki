# BlobHeap Class
 

Represents a private heap in memory for a collection of blobs.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="https://docs.microsoft.com/dotnet/api/system.runtime.constrainedexecution.criticalfinalizerobject" target="_blank">System.Runtime.ConstrainedExecution.CriticalFinalizerObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">System.Runtime.InteropServices.SafeHandle</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DataTools.Memory.BlobHeap<br />
**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public class BlobHeap : SafeHandle, IMemoryHeap<Blob>
```

**VB**<br />
``` VB
Public Class BlobHeap
	Inherits SafeHandle
	Implements IMemoryHeap(Of Blob)
```

The BlobHeap type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_BlobHeap__ctor">BlobHeap()</a></td><td>
Create a new heap with an initial size of the system page size.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_BlobHeap__ctor_1">BlobHeap(IntPtr)</a></td><td>
Create a new heap with an initial size and an unlimited maximum size.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_BlobHeap__ctor_2">BlobHeap(IntPtr, IntPtr)</a></td><td>
Create a new heap with an initial size and a maximum size.</td></tr></table>&nbsp;
<a href="#blobheap-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_DataTools_Memory_BlobHeap_DefaultHeap">DefaultHeap</a></td><td>
Gets or sets the default heap for creating all new instances of Blob in this process.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_BlobHeap_HasMaxSize">HasMaxSize</a></td><td>
Returns true if this heap has a maximum size.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_BlobHeap_InitialSize">InitialSize</a></td><td>
Returns the initial size of the heap.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.isclosed#System_Runtime_InteropServices_SafeHandle_IsClosed" target="_blank">IsClosed</a></td><td>
Gets a value indicating whether the handle is closed.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_BlobHeap_IsInvalid">IsInvalid</a></td><td>
Returns a value indicating that the heap is invalid.
 (Overrides <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.isinvalid#System_Runtime_InteropServices_SafeHandle_IsInvalid" target="_blank">SafeHandle.IsInvalid</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_BlobHeap_MaxSize">MaxSize</a></td><td>
Returns the maximum size of the heap.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_DataTools_Memory_BlobHeap_ProcessHeap">ProcessHeap</a></td><td>
Returns the process heap wrapped in a BlobHeap object.</td></tr></table>&nbsp;
<a href="#blobheap-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.close#System_Runtime_InteropServices_SafeHandle_Close" target="_blank">Close</a></td><td>
Marks the handle for releasing and freeing resources.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_BlobHeap_CreateObject">CreateObject</a></td><td>
Create a new memory object from this heap.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.dangerousaddref#System_Runtime_InteropServices_SafeHandle_DangerousAddRef_System_Boolean__" target="_blank">DangerousAddRef</a></td><td>
Manually increments the reference counter on <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a> instances.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.dangerousgethandle#System_Runtime_InteropServices_SafeHandle_DangerousGetHandle" target="_blank">DangerousGetHandle</a></td><td>
Returns the value of the <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.handle" target="_blank">handle</a> field.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.dangerousrelease#System_Runtime_InteropServices_SafeHandle_DangerousRelease" target="_blank">DangerousRelease</a></td><td>
Manually decrements the reference counter on a <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a> instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_BlobHeap_DestroyObject">DestroyObject</a></td><td>
Destroys the object, and calls its IDisposable.Dispose method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.dispose#System_Runtime_InteropServices_SafeHandle_Dispose" target="_blank">Dispose()</a></td><td>
Releases all resources used by the <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a> class.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.dispose#System_Runtime_InteropServices_SafeHandle_Dispose_System_Boolean_" target="_blank">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a> class specifying whether to perform a normal dispose operation.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.finalize#System_Runtime_InteropServices_SafeHandle_Finalize" target="_blank">Finalize</a></td><td>
Frees all resources associated with the handle.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_BlobHeap_GetMembers">GetMembers</a></td><td>
Returns an array of objects created from this heap</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DataTools_Memory_BlobHeap_ReleaseHandle">ReleaseHandle</a></td><td>
Release the handle and destroy the heap.
 (Overrides <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.releasehandle#System_Runtime_InteropServices_SafeHandle_ReleaseHandle" target="_blank">SafeHandle.ReleaseHandle()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.sethandle#System_Runtime_InteropServices_SafeHandle_SetHandle_System_IntPtr_" target="_blank">SetHandle</a></td><td>
Sets the handle to the specified pre-existing handle.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.sethandleasinvalid#System_Runtime_InteropServices_SafeHandle_SetHandleAsInvalid" target="_blank">SetHandleAsInvalid</a></td><td>
Marks a handle as no longer used.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr></table>&nbsp;
<a href="#blobheap-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.handle" target="_blank">handle</a></td><td>
Specifies the handle to be wrapped.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr></table>&nbsp;
<a href="#blobheap-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />