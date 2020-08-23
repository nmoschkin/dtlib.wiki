# SafePtr Class
 

The SafePtr class. Drop-in replacement for IntPtr. Use anywhere you use IntPtr. Inherits from SafeHandle ... will self-dispose, if necessary.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="https://docs.microsoft.com/dotnet/api/system.runtime.constrainedexecution.criticalfinalizerobject" target="_blank">System.Runtime.ConstrainedExecution.CriticalFinalizerObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">System.Runtime.InteropServices.SafeHandle</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DataTools.Memory.SafePtr<br />
**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public class SafePtr : SafeHandle, ICloneable, 
	IEnumerable<byte>, IEnumerable<char>, IEquatable<SafePtr>, 
	IEquatable<IntPtr>, IEquatable<MemPtr>
```

**VB**<br />
``` VB
Public Class SafePtr
	Inherits SafeHandle
	Implements ICloneable, IEnumerable(Of Byte), 
	IEnumerable(Of Char), IEquatable(Of SafePtr), IEquatable(Of IntPtr), 
	IEquatable(Of MemPtr)
```

The SafePtr type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr__ctor">SafePtr()</a></td><td>
Initializes a new instance of the SafePtr class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr__ctor_1">SafePtr(Int32)</a></td><td>
Initialize a new instance of this structure and allocate a memory block of the specified size.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr__ctor_2">SafePtr(Int64)</a></td><td>
Initialize a new instance of this structure and allocate a memory block of the specified size.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr__ctor_3">SafePtr(IntPtr, Boolean)</a></td><td>
Initialize a new instance of this structure with the specified memory pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr__ctor_4">SafePtr(UIntPtr, Boolean)</a></td><td>
Initialize a new instance of this structure with the specified memory pointer.</td></tr></table>&nbsp;
<a href="#safeptr-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_SafePtr_ByteAt">ByteAt</a></td><td>
Retrieves or sets an individual byte at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_SafePtr_CharAt">CharAt</a></td><td>
Retrieves or sets an individual Unicode character at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_SafePtr_CharAtAbsolute">CharAtAbsolute</a></td><td>
Retrieves or sets an individual Unicode character at the specified byte position in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_SafePtr_DecimalAt">DecimalAt</a></td><td>
Retrieves or sets an individual Decimal at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_SafePtr_DecimalAtAbsolute">DecimalAtAbsolute</a></td><td>
Retrieves or sets an individual Decimal at the specified byte position in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_SafePtr_DoubleAt">DoubleAt</a></td><td>
Retrieves or sets an individual Double at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_SafePtr_DoubleAtAbsolute">DoubleAtAbsolute</a></td><td>
Retrieves or sets an individual Double at the specified byte position in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_SafePtr_GuidAt">GuidAt</a></td><td>
Retrieves or sets an individual GUID structure at the specified index in the buffer treated as an array of GUIDs.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_SafePtr_GuidAtAbsolute">GuidAtAbsolute</a></td><td>
Retrieves or sets an individual GUID structure at the specified absolute byte index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_SafePtr_IntegerAt">IntegerAt</a></td><td>
Retrieves or sets an individual Integer at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_SafePtr_IntegerAtAbsolute">IntegerAtAbsolute</a></td><td>
Retrieves or sets an individual Integer at the specified byte position in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.isclosed#System_Runtime_InteropServices_SafeHandle_IsClosed" target="_blank">IsClosed</a></td><td>
Gets a value indicating whether the handle is closed.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_SafePtr_Length">Length</a></td><td>
Gets or sets the length of the simple buffer. If the buffer is already allocated in a certain mode, that mode is retained. Newly allocated memory is automatically zeroed-out.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_SafePtr_LongAt">LongAt</a></td><td>
Retrieves or sets an individual Long at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_SafePtr_LongAtAbsolute">LongAtAbsolute</a></td><td>
Retrieves or sets an individual Long at the specified byte position in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_SafePtr_MemoryType">MemoryType</a></td><td>
Gets or sets a value indicating the kind of memory to allocate.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_SafePtr_SByteAt">SByteAt</a></td><td>
Retrieves or sets an individual signed byte at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_SafePtr_ShortAt">ShortAt</a></td><td>
Retrieves or sets an individual Short at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_SafePtr_ShortAtAbsolute">ShortAtAbsolute</a></td><td>
Retrieves or sets an individual Short at the specified byte position in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_SafePtr_SingleAt">SingleAt</a></td><td>
Retrieves or sets an individual Single at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_SafePtr_SingleAtAbsolute">SingleAtAbsolute</a></td><td>
Retrieves or sets an individual Single at the specified byte position in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_SafePtr_StringIndirectAt">StringIndirectAt</a></td><td>
Returns a string from a pointer stored at a memory location in this object's pointer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_SafePtr_UIntegerAt">UIntegerAt</a></td><td>
Retrieves or sets an individual UInteger at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_SafePtr_UIntegerAtAbsolute">UIntegerAtAbsolute</a></td><td>
Retrieves or sets an individual UInteger at the specified byte position in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_SafePtr_ULongAt">ULongAt</a></td><td>
Retrieves or sets an individual ULong at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_SafePtr_ULongAtAbsolute">ULongAtAbsolute</a></td><td>
Retrieves or sets an individual ULong at the specified byte position in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_SafePtr_UShortAt">UShortAt</a></td><td>
Retrieves or sets an individual UShort at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_SafePtr_UShortAtAbsolute">UShortAtAbsolute</a></td><td>
Retrieves or sets an individual UShort at the specified byte position in the buffer.</td></tr></table>&nbsp;
<a href="#safeptr-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_Alloc">Alloc</a></td><td>
Allocate a new memory buffer on the process heap.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_BSTR">BSTR</a></td><td>
Returns the results of the buffer as if it were a BSTR type String.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_CalculateCrc32">CalculateCrc32()</a></td><td>
Calculate the CRC 32 for the block of memory represented by this structure.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_CalculateCrc32_1">CalculateCrc32(Int32)</a></td><td>
Calculate the CRC 32 for the block of memory represented by this structure.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_CalculateCrc32_2">CalculateCrc32(IntPtr)</a></td><td>
Calculate the CRC 32 for the block of memory represented by this structure.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_CalculateCrc32_3">CalculateCrc32(IntPtr, Int32)</a></td><td>
Calculate the CRC 32 for the block of memory represented by this structure.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_Clear">Clear</a></td><td>
Clears the entire object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_Clone">Clone</a></td><td>
Creates an exact copy of the memory associated with this pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.close#System_Runtime_InteropServices_SafeHandle_Close" target="_blank">Close</a></td><td>
Marks the handle for releasing and freeing resources.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_Consume">Consume</a></td><td>
Consumes the buffer in both directions from specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_ConsumeChar">ConsumeChar</a></td><td>
Consumes the buffer in both directions from specified character index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_CopyFrom">CopyFrom</a></td><td>
Copies memory from another memory pointer into this one. If this one is not yet allocated, it will automatically be allocated to the size specified.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_SafePtr_CopyMemory">CopyMemory</a></td><td>
Copies one memory location to another.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_SafePtr_CopyMemoryLong">CopyMemoryLong</a></td><td>
Copies one memory location to another, long version.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_CopyTo">CopyTo</a></td><td>
Copies memory from this memory pointer into the pointer specified.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.dangerousaddref#System_Runtime_InteropServices_SafeHandle_DangerousAddRef_System_Boolean__" target="_blank">DangerousAddRef</a></td><td>
Manually increments the reference counter on <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a> instances.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.dangerousgethandle#System_Runtime_InteropServices_SafeHandle_DangerousGetHandle" target="_blank">DangerousGetHandle</a></td><td>
Returns the value of the <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.handle" target="_blank">handle</a> field.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.dangerousrelease#System_Runtime_InteropServices_SafeHandle_DangerousRelease" target="_blank">DangerousRelease</a></td><td>
Manually decrements the reference counter on a <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a> instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_Delete">Delete</a></td><td>
Delete the memory from the specified index. Calls PullIn.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_DeleteChar">DeleteChar</a></td><td>
Delete the memory from the specified character index. Calls PullIn.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.dispose#System_Runtime_InteropServices_SafeHandle_Dispose" target="_blank">Dispose()</a></td><td>
Releases all resources used by the <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a> class.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.dispose#System_Runtime_InteropServices_SafeHandle_Dispose_System_Boolean_" target="_blank">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a> class specifying whether to perform a normal dispose operation.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.finalize#System_Runtime_InteropServices_SafeHandle_Finalize" target="_blank">Finalize</a></td><td>
Frees all resources associated with the handle.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_Free">Free</a></td><td>
Frees the resources allocated by the current object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_FromBlittableStructArray__1">FromBlittableStructArray(T)</a></td><td>
Copies a blittable structure array into the buffer, initializing a new buffer, if necessary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_FromBlittableStructArrayAt__1">FromBlittableStructArrayAt(T)</a></td><td>
Copies a blittable structure array into the buffer at the specified index, initializing a new buffer, if necessary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_FromStruct__1">FromStruct(T)</a></td><td>
Sets the contents of a structure into an unmanaged pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_FromStructAt__1">FromStructAt(T)</a></td><td>
Sets the contents of a structure into a memory buffer at the specified byte index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_GrabAsciiString">GrabAsciiString(IntPtr)</a></td><td>
Grabs a null-terminated ASCII string from a position relative to the memory pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_GrabAsciiString_1">GrabAsciiString(IntPtr, Int32)</a></td><td>
Grabs a null-terminated ASCII string from a position relative to the memory pointer with the exact specified length. No null-termination checking is performed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_GrabSBytes">GrabSBytes</a></td><td>
Get an array of sbytes at the specified position of the specified length.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_GrabString">GrabString(IntPtr)</a></td><td>
Grabs a null-terminated Unicode string from a position relative to the memory pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_GrabString_1">GrabString(IntPtr, Int32)</a></td><td>
Grabs a null-terminated Unicode string from a position relative to the memory pointer with the exact specified length. No null-termination checking is performed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_GrabStringArray">GrabStringArray</a></td><td>
Grabs a null-terminated Unicode string array (MULTISZ) from a position relative to the memory pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_GrabStringFromPointerAt">GrabStringFromPointerAt</a></td><td>
Grabs a null-terminated Unicode string from a pointer at a the specified position, in an array of pointers, relative to the memory pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_GrabStringFromPointerAtAbsolute">GrabStringFromPointerAtAbsolute</a></td><td>
Grabs a null-terminated Unicode string from a pointer at a the specified position relative to the memory pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_GrabUtf8String">GrabUtf8String(IntPtr)</a></td><td>
Grabs a null-terminated UTF-8 string from a position relative to the memory pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_GrabUtf8String_1">GrabUtf8String(IntPtr, Int32)</a></td><td>
Grabs a null-terminated UTF8 string from a position relative to the memory pointer with the exact specified length. No null-termination checking is performed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_Insert">Insert(Int64, Byte[], Boolean)</a></td><td>
Inserts the specified bytes at the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_Insert_1">Insert(Int64, Char[], Boolean)</a></td><td>
Inserts the specified characters at the specified character index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_LpwStr">LpwStr</a></td><td>
Returns the contents of this buffer as a string.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_NetAlloc">NetAlloc</a></td><td>
Allocate a network API compatible memory buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_NetFree">NetFree</a></td><td>
Free a network API compatible memory buffer previously allocated with NetAlloc.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_Part">Part</a></td><td>
Parts the string in both directions from index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_PullIn">PullIn</a></td><td>
Pulls the data in from the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_PullInChar">PullInChar</a></td><td>
Pulls the data in from the specified character index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_PushOut">PushOut</a></td><td>
Extend the buffer from the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_PushOutChar">PushOutChar</a></td><td>
Extend the buffer from the specified character index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_ReAlloc">ReAlloc</a></td><td>
Reallocate a memory buffer with a new size on the process heap.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_Reverse">Reverse</a></td><td>
Reverses the entire memory pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_SetBytes">SetBytes</a></td><td>
Sets the memory at the specified index to the specified byte array.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.sethandle#System_Runtime_InteropServices_SafeHandle_SetHandle_System_IntPtr_" target="_blank">SetHandle</a></td><td>
Sets the handle to the specified pre-existing handle.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.sethandleasinvalid#System_Runtime_InteropServices_SafeHandle_SetHandleAsInvalid" target="_blank">SetHandleAsInvalid</a></td><td>
Marks a handle as no longer used.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_SetLength">SetLength</a></td><td>
Sets the length of the memory block.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_SetString">SetString(IntPtr, String)</a></td><td>
Sets the memory at the specified byte index to the specified string. A null termination character is appended to the string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_SetString_1">SetString(IntPtr, String, Encoding)</a></td><td>
Sets the memory at the specified byte index to the specified string using the optional specified encoding. A null termination character is appended to the string before the encoding conversion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_SetStringAtPointer">SetStringAtPointer</a></td><td>
Sets a buffer referenced by the memory at the specified byte index to the specified string. A null termination character is appended to the string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_SetStringAtPointerIndex">SetStringAtPointerIndex</a></td><td>
Sets a buffer referenced by the memory at the specified handle index to the specified string. A null termination character is appended to the string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_Slide">Slide</a></td><td>
Slides a block of memory toward the beginning or toward the end of the memory buffer, moving the memory around it to the other side.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_SlideChar">SlideChar</a></td><td>
Slides a block of memory as Unicode characters toward the beginning or toward the end of the buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_StrLen">StrLen</a></td><td>
Returns the length of a null-terminated Unicode string at the specified byteIndex.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_ToBlittableStructArray__1">ToBlittableStructArray(T)</a></td><td>
Copies the contents of the buffer into a blittable structure array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_ToBlittableStructArrayAt__1">ToBlittableStructArrayAt(T)</a></td><td>
Copies the contents of the buffer at the specified index into a blittable structure array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_ToString">ToString</a></td><td>
Copies the memory pointer into a string and returns the value.
 (Overrides <a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString" target="_blank">Object.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_ToStruct__1">ToStruct(T)</a></td><td>
Converts the contents of an unmanaged pointer into a structure.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_ToStructAt__1">ToStructAt(T)</a></td><td>
Converts the contents of an unmanaged pointer at the specified byte index into a structure.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_VirtualAlloc">VirtualAlloc</a></td><td>
Allocats a region of virtual memory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_VirtualFree">VirtualFree</a></td><td>
Frees a region of memory previously allocated with VirtualAlloc.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_VirtualLength">VirtualLength</a></td><td>
Returns the size of a region of virtual memory previously allocated with VirtualAlloc.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_ZeroMemory">ZeroMemory()</a></td><td>
Clears all the memory</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_ZeroMemory_1">ZeroMemory(Int64)</a></td><td>
Clears all memory to the specified length.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SafePtr_ZeroMemory_2">ZeroMemory(Int64, Int64)</a></td><td>
Clears all the memory starting at the specified byte index for the specified length.</td></tr></table>&nbsp;
<a href="#safeptr-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.handle" target="_blank">handle</a></td><td>
Specifies the handle to be wrapped.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr></table>&nbsp;
<a href="#safeptr-class">Back to Top</a>

## Remarks


## See Also


#### Reference
<a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />