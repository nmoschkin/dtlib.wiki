# Blob Class
 

Exhaustive multipurpose memory manipulation class.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="https://docs.microsoft.com/dotnet/api/system.runtime.constrainedexecution.criticalfinalizerobject" target="_blank">System.Runtime.ConstrainedExecution.CriticalFinalizerObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">System.Runtime.InteropServices.SafeHandle</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DataTools.Memory.Blob<br />
**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
[TypeConverterAttribute(typeof(BlobConverter))]
public class Blob : SafeHandle, IEquatable<SafeHandle>, 
	IEquatable<UIntPtr>, IEquatable<MemPtr>, IEquatable<IntPtr>, 
	IEquatable<SafePtr>, IEquatable<Blob>
```

**VB**<br />
``` VB
<TypeConverterAttribute(GetType(BlobConverter))>
Public Class Blob
	Inherits SafeHandle
	Implements IEquatable(Of SafeHandle), IEquatable(Of UIntPtr), 
	IEquatable(Of MemPtr), IEquatable(Of IntPtr), IEquatable(Of SafePtr), 
	IEquatable(Of Blob)
```

The Blob type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_ActualLength">ActualLength</a></td><td>
Returns the actual length of the buffer as initialized by the operating system.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_AutoDouble">AutoDouble</a></td><td>
Gets or sets a value indicating whether to double the size of the BufferExtend with each subsequent increase.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_BaseType">BaseType</a></td><td>
Gets the last known type of the contained value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_BlobType">BlobType</a></td><td>
Returns the BlobType.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_BufferExtend">BufferExtend</a></td><td>
Gets or sets a value that indicates the buffer extension threshold, in bytes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_ByteAt">ByteAt</a></td><td>
Retrieves or sets an individual byte at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_CharAt">CharAt</a></td><td>
Retrieves or sets an individual Unicode character at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_CharAtAbsolute">CharAtAbsolute</a></td><td>
Retrieves or sets an individual Unicode character at the specified byte position in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_ClipNext">ClipNext</a></td><td>
Returns the start position of the next clip</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_Count">Count</a></td><td>
Gets or sets the number of elements. This property's value depends on the BlobType. If the BlobType is Integer, then Length = Count * 4.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_DecimalAt">DecimalAt</a></td><td>
Retrieves or sets an individual Decimal at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_DecimalAtAbsolute">DecimalAtAbsolute</a></td><td>
Retrieves or sets an individual Decimal at the specified byte position in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_DoubleAt">DoubleAt</a></td><td>
Retrieves or sets an individual Double at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_DoubleAtAbsolute">DoubleAtAbsolute</a></td><td>
Retrieves or sets an individual Double at the specified byte position in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_ElementSize">ElementSize</a></td><td>
Gets the size</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_ElementType">ElementType</a></td><td>
Gets the last known element type of the contained value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_GuidAt">GuidAt</a></td><td>
Retrieves or sets an individual GUID structure at the specified index in the buffer treated as an array of GUIDs.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_GuidAtAbsolute">GuidAtAbsolute</a></td><td>
Retrieves or sets an individual GUID structure at the specified absolute byte index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_InBufferMode">InBufferMode</a></td><td>
Gets or sets a value indicating whether or not the blob behaves as an extending buffer or an absolute memory representation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_IntegerAt">IntegerAt</a></td><td>
Retrieves or sets an individual Integer at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_IntegerAtAbsolute">IntegerAtAbsolute</a></td><td>
Retrieves or sets an individual Integer at the specified byte position in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_IsArray">IsArray</a></td><td>
Gets a value indicating whether the virtual element is an array. Returns true for strings with more than one character since all strings are interally referred to as Char</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_IsBigInteger">IsBigInteger</a></td><td>
Gets a value indicating whether the virtual element is a System.Numerics.BigInteger.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.isclosed#System_Runtime_InteropServices_SafeHandle_IsClosed" target="_blank">IsClosed</a></td><td>
Gets a value indicating whether the handle is closed.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_IsFloat">IsFloat</a></td><td>
Gets a value indicating whether the virtual element is a floating point number.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_IsNumber">IsNumber</a></td><td>
Gets a value indicating whether the virtual element is numeric</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_IsString">IsString</a></td><td>
Gets or sets</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_Item">Item</a></td><td>
Gets each value as if part of an array. Returns a new blob containing the bytes for exactly that element.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_Length">Length</a></td><td>
Gets or sets the length of the Blob data stream.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_LongAt">LongAt</a></td><td>
Retrieves or sets an individual Long at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_LongAtAbsolute">LongAtAbsolute</a></td><td>
Retrieves or sets an individual Long at the specified byte position in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_MaxBlobPrintNum">MaxBlobPrintNum</a></td><td>
Defines a threshold after which arrays will not convert to strings, or zero for no limit (default).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_MemoryType">MemoryType</a></td><td>
Gets or sets a value indicating the kind of memory to allocate.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_DataTools_Memory_Blob_ParseStrings">ParseStrings</a></td><td>
Sets the global behavior for attempting to parse string input for content.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_SByteAt">SByteAt</a></td><td>
Retrieves or sets an individual signed byte at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_ShortAt">ShortAt</a></td><td>
Retrieves or sets an individual Short at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_ShortAtAbsolute">ShortAtAbsolute</a></td><td>
Retrieves or sets an individual Short at the specified byte position in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_SingleAt">SingleAt</a></td><td>
Retrieves or sets an individual Single at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_SingleAtAbsolute">SingleAtAbsolute</a></td><td>
Retrieves or sets an individual Single at the specified byte position in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_StringCatNoNull">StringCatNoNull</a></td><td>
Specifies that we do not append null terminators to strings that are concatenated with this Blob. Applies only when concatenating a string to an existing blob.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_StringIndirectAt">StringIndirectAt</a></td><td>
Returns a string from a pointer stored at a memory location in this object's pointer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_UIntegerAt">UIntegerAt</a></td><td>
Retrieves or sets an individual UInteger at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_UIntegerAtAbsolute">UIntegerAtAbsolute</a></td><td>
Retrieves or sets an individual UInteger at the specified byte position in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_ULongAt">ULongAt</a></td><td>
Retrieves or sets an individual ULong at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_ULongAtAbsolute">ULongAtAbsolute</a></td><td>
Retrieves or sets an individual ULong at the specified byte position in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_UShortAt">UShortAt</a></td><td>
Retrieves or sets an individual UShort at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_Blob_UShortAtAbsolute">UShortAtAbsolute</a></td><td>
Retrieves or sets an individual UShort at the specified byte position in the buffer.</td></tr></table>&nbsp;
<a href="#blob-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_Align">Align</a></td><td>
Align the byte array to the byte length of the current type. If the byte array is empty, it is initialized to contain exactly 1 element of the current type. Align also performs array to scalar conversion when the condition that Length</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_Alloc">Alloc</a></td><td>
Allocate a new memory buffer on the process heap.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Blob_BlobTypeSize">BlobTypeSize</a></td><td>
Returns the element size of the specified BlobType</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Blob_BlobTypeToType">BlobTypeToType</a></td><td>
Converts a BlobTypes value to a System.Type</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_BSTR">BSTR</a></td><td>
Returns the results of the buffer as if it were a BSTR type String.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_CalculateCrc32">CalculateCrc32()</a></td><td>
Calculate the CRC 32 for the block of memory represented by this structure.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_CalculateCrc32_1">CalculateCrc32(Int32)</a></td><td>
Calculate the CRC 32 for the block of memory represented by this structure.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_CalculateCrc32_2">CalculateCrc32(IntPtr)</a></td><td>
Calculate the CRC 32 for the block of memory represented by this structure.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_CalculateCrc32_3">CalculateCrc32(IntPtr, Int32)</a></td><td>
Calculate the CRC 32 for the block of memory represented by this structure.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_Clear">Clear</a></td><td>
Clears the entire object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_Clip">Clip(Int32, BlobTypes)</a></td><td>
Returns a clip of the buffer as the given type</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_Clip_3">Clip(Int32, Type)</a></td><td>
Returns a clip of the buffer as the given type</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_Clip_1">Clip(Int32, Int32, BlobTypes)</a></td><td>
Returns a clip of the buffer as the given type</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_Clip_2">Clip(Int32, Int32, Type)</a></td><td>
Returns a clip of the buffer as the given type</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_ClipReset">ClipReset</a></td><td>
Resets the clip count</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_ClipSeek">ClipSeek</a></td><td>
Seeks to the specified clip position.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.close#System_Runtime_InteropServices_SafeHandle_Close" target="_blank">Close</a></td><td>
Marks the handle for releasing and freeing resources.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_Concat">Concat</a></td><td>
Concat into this byte array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_Consume">Consume</a></td><td>
Consumes the buffer in both directions from specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_ConsumeChar">ConsumeChar</a></td><td>
Consumes the buffer in both directions from specified character index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_CopyFrom">CopyFrom</a></td><td>
Copies memory from another memory pointer into this one. If this one is not yet allocated, it will automatically be allocated to the size specified.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Blob_CopyMemory">CopyMemory</a></td><td>
Copies one memory location to another.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Blob_CopyMemoryLong">CopyMemoryLong</a></td><td>
Copies one memory location to another, long version.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_CopyTo">CopyTo(Byte[], Int32)</a></td><td>
Copies the buffer into the specified byte array starting at the optional startIndex</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_CopyTo_3">CopyTo(IntPtr, IntPtr)</a></td><td>
Copies memory from this memory pointer into the pointer specified.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_CopyTo_1">CopyTo(Byte[], Int32, Int32)</a></td><td>
Copies the buffer into the specified byte array starting at the startIndex with the specified length.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_CopyTo_2">CopyTo(Int32, Byte[], Int32, Int32)</a></td><td>
Copies the buffer into the specified byte array starting at the startIndex with the specified length.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.dangerousaddref#System_Runtime_InteropServices_SafeHandle_DangerousAddRef_System_Boolean__" target="_blank">DangerousAddRef</a></td><td>
Manually increments the reference counter on <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a> instances.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.dangerousgethandle#System_Runtime_InteropServices_SafeHandle_DangerousGetHandle" target="_blank">DangerousGetHandle</a></td><td>
Returns the value of the <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.handle" target="_blank">handle</a> field.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.dangerousrelease#System_Runtime_InteropServices_SafeHandle_DangerousRelease" target="_blank">DangerousRelease</a></td><td>
Manually decrements the reference counter on a <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a> instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_Delete">Delete</a></td><td>
Delete the memory from the specified index. Calls PullIn.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_DeleteChar">DeleteChar</a></td><td>
Delete the memory from the specified character index. Calls PullIn.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.dispose#System_Runtime_InteropServices_SafeHandle_Dispose" target="_blank">Dispose()</a></td><td>
Releases all resources used by the <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a> class.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.dispose#System_Runtime_InteropServices_SafeHandle_Dispose_System_Boolean_" target="_blank">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a> class specifying whether to perform a normal dispose operation.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.finalize#System_Runtime_InteropServices_SafeHandle_Finalize" target="_blank">Finalize</a></td><td>
Frees all resources associated with the handle.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_Free">Free</a></td><td>
Frees the resources allocated by the current object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_FromBlittableStructArray__1">FromBlittableStructArray(T)</a></td><td>
Copies a blittable structure array into the buffer, initializing a new buffer, if necessary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_FromBlittableStructArrayAt__1">FromBlittableStructArrayAt(T)</a></td><td>
Copies a blittable structure array into the buffer at the specified index, initializing a new buffer, if necessary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_FromStruct__1">FromStruct(T)</a></td><td>
Sets the contents of a structure into an unmanaged pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_FromStructAt__1">FromStructAt(T)</a></td><td>
Sets the contents of a structure into a memory buffer at the specified byte index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_GrabAsciiString">GrabAsciiString(IntPtr)</a></td><td>
Grabs a null-terminated ASCII string from a position relative to the memory pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_GrabAsciiString_1">GrabAsciiString(IntPtr, Int32)</a></td><td>
Grabs a null-terminated ASCII string from a position relative to the memory pointer with the exact specified length. No null-termination checking is performed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_GrabSBytes">GrabSBytes</a></td><td>
Get an array of sbytes at the specified position of the specified length.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_GrabString">GrabString(IntPtr)</a></td><td>
Grabs a null-terminated Unicode string from a position relative to the memory pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_GrabString_1">GrabString(IntPtr, Int32)</a></td><td>
Grabs a null-terminated Unicode string from a position relative to the memory pointer with the exact specified length. No null-termination checking is performed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_GrabStringArray">GrabStringArray</a></td><td>
Grabs a null-terminated Unicode string array (MULTISZ) from a position relative to the memory pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_GrabStringFromPointerAt">GrabStringFromPointerAt</a></td><td>
Grabs a null-terminated Unicode string from a pointer at a the specified position, in an array of pointers, relative to the memory pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_GrabStringFromPointerAtAbsolute">GrabStringFromPointerAtAbsolute</a></td><td>
Grabs a null-terminated Unicode string from a pointer at a the specified position relative to the memory pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_GrabUtf8String">GrabUtf8String(IntPtr)</a></td><td>
Grabs a null-terminated UTF-8 string from a position relative to the memory pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_GrabUtf8String_1">GrabUtf8String(IntPtr, Int32)</a></td><td>
Grabs a null-terminated UTF8 string from a position relative to the memory pointer with the exact specified length. No null-termination checking is performed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_Insert">Insert(Int64, Byte[], Boolean)</a></td><td>
Inserts the specified bytes at the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_Insert_1">Insert(Int64, Char[], Boolean)</a></td><td>
Inserts the specified characters at the specified character index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_LpwStr">LpwStr</a></td><td>
Returns the contents of this buffer as a string.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Blob_MoveToHeap">MoveToHeap</a></td><td>
Moves the specified blob to the specified heap, copying and freeing memory, if necessary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_NetAlloc">NetAlloc</a></td><td>
Allocate a network API compatible memory buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_NetFree">NetFree</a></td><td>
Free a network API compatible memory buffer previously allocated with NetAlloc.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Blob_Parse">Parse(Char[])</a></td><td>
Parses a string into the byte array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Blob_Parse_1">Parse(String)</a></td><td>
Parses a string into the byte array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_Part">Part</a></td><td>
Parts the string in both directions from index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_PullIn">PullIn</a></td><td>
Pulls the data in from the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_PullInChar">PullInChar</a></td><td>
Pulls the data in from the specified character index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_PushOut">PushOut</a></td><td>
Extend the buffer from the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_PushOutChar">PushOutChar</a></td><td>
Extend the buffer from the specified character index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_ReAlloc">ReAlloc</a></td><td>
Reallocate a memory buffer with a new size on the process heap.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Blob_ReRank">ReRank(Blob, BlobTypes)</a></td><td>
Attempts to re-rank the specified blob, increasing or decreasing the type length as needed. This is not a coercion; the array, itself, is redimmed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Blob_ReRank_1">ReRank(Blob, Type)</a></td><td>
Attempts to re-rank the specified blob, increasing or decreasing the type length as needed. This is not a coercion; the array, itself, is redimmed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Blob_ReRankMax">ReRankMax(Blob, Blob)</a></td><td>
Rerank one blob to match another blob, using the maximum type length of the two.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Blob_ReRankMax_1">ReRankMax(Blob, BlobTypes, BlobTypes)</a></td><td>
Attempts to re-rank the specified blob to the maximum of two types, increasing the type length as needed. This is not a coercion; the array, itself, is redimmed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Blob_ReRankMax_2">ReRankMax(Blob, Type, Type)</a></td><td>
Attempts to re-rank the specified blob to the maximum of two types, increasing the type length as needed. This is not a coercion; the array, itself, is redimmed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Blob_ReRankMin">ReRankMin(Blob, Blob)</a></td><td>
Rerank one blob to match another blob, using the minimum type length of the two.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Blob_ReRankMin_1">ReRankMin(Blob, BlobTypes, BlobTypes)</a></td><td>
Attempts to re-rank the specified blob to the minimum of two types, decreasing the type length as needed. This is not a coercion; the array, itself, is redimmed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Blob_ReRankMin_2">ReRankMin(Blob, Type, Type)</a></td><td>
Attempts to re-rank the specified blob to the minimum of two types, decreasing the type length as needed. This is not a coercion; the array, itself, is redimmed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_Reverse">Reverse</a></td><td>
Reverses the entire memory pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_SetAt">SetAt(Int64, Char[])</a></td><td>
Sets the specified character array into the blob at the specified index</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_SetAt_1">SetAt(Int64, Object)</a></td><td>
Sets the bytes of the specified object to the blob.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_SetAt_2">SetAt(Int64, String)</a></td><td>
Sets the specified character array into the blob at the specified index</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_SetBytes">SetBytes</a></td><td>
Sets the memory at the specified index to the specified byte array.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.sethandle#System_Runtime_InteropServices_SafeHandle_SetHandle_System_IntPtr_" target="_blank">SetHandle</a></td><td>
Sets the handle to the specified pre-existing handle.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.sethandleasinvalid#System_Runtime_InteropServices_SafeHandle_SetHandleAsInvalid" target="_blank">SetHandleAsInvalid</a></td><td>
Marks a handle as no longer used.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_SetLength">SetLength</a></td><td>
Sets the length of the memory block.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_SetString">SetString(IntPtr, String)</a></td><td>
Sets the memory at the specified byte index to the specified string. A null termination character is appended to the string. This method only auto-allocates if the buffer pointer is null. If the buffer pointer is not null, it is up to the caller to make sure that sufficient memory has been allocated to execute this task.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_SetString_1">SetString(IntPtr, String, Encoding)</a></td><td>
Sets the memory at the specified byte index to the specified string using the optional specified encoding. A null termination character is appended to the string before the encoding conversion. This function attempts to ensure sufficient memory allocation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_SetStringArray">SetStringArray(IntPtr, String[])</a></td><td>
Writes the specified string array to the specified byte index using the specified optional character encoding. A null termination character is appended to the string before the encoding conversion. This function will auto-allocate memory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_SetStringArray_1">SetStringArray(IntPtr, String[], Encoding)</a></td><td>
Writes the specified string array to the specified byte index using the specified optional character encoding. A null termination character is appended to the string before the encoding conversion. This function attempts to ensure sufficient memory allocation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_SetStringAtPointer">SetStringAtPointer</a></td><td>
Sets a buffer referenced by the memory at the specified byte index to the specified string. A null termination character is appended to the string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_SetStringAtPointerIndex">SetStringAtPointerIndex</a></td><td>
Sets a buffer referenced by the memory at the specified handle index to the specified string. A null termination character is appended to the string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_Skip">Skip</a></td><td>
Skips a clip.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_Slide">Slide</a></td><td>
Slides a block of memory toward the beginning or toward the end of the memory buffer, moving the memory around it to the other side.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_SlideChar">SlideChar</a></td><td>
Slides a block of memory as Unicode characters toward the beginning or toward the end of the buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_StrLen">StrLen</a></td><td>
Returns the length of a null-terminated Unicode string at the specified byteIndex.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_ToBlittableStructArray__1">ToBlittableStructArray(T)</a></td><td>
Copies the contents of the buffer into a blittable structure array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_ToBlittableStructArrayAt__1">ToBlittableStructArrayAt(T)</a></td><td>
Copies the contents of the buffer at the specified index into a blittable structure array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_ToStruct__1">ToStruct(T)</a></td><td>
Converts the contents of an unmanaged pointer into a structure.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_ToStructAt__1">ToStructAt(T)</a></td><td>
Converts the contents of an unmanaged pointer at the specified byte index into a structure.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Blob_TryParseObject">TryParseObject</a></td><td>
Attempts to parse a supported object represented by the string into the Blob.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_TypeAlign">TypeAlign</a></td><td>
Coerces the blob into the specific type. This can result in unpredictable behavior if not used carefully. Align() is always called in TypeAlign.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_Blob_TypeToBlobType">TypeToBlobType</a></td><td>
Converts a System.Type to a BlobTypes value</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_VirtualAlloc">VirtualAlloc</a></td><td>
Allocates a region of virtual memory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_VirtualFree">VirtualFree</a></td><td>
Frees a region of memory previously allocated with VirtualAlloc.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_VirtualLength">VirtualLength</a></td><td>
Returns the size of a region of virtual memory previously allocated with VirtualAlloc.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_ZeroMemory">ZeroMemory()</a></td><td>
Clears all the memory</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_ZeroMemory_1">ZeroMemory(Int64)</a></td><td>
Clears all memory to the specified length.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_Blob_ZeroMemory_2">ZeroMemory(Int64, Int64)</a></td><td>
Clears all the memory starting at the specified byte index for the specified length.</td></tr></table>&nbsp;
<a href="#blob-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle.handle" target="_blank">handle</a></td><td>
Specifies the handle to be wrapped.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DataTools_Memory_Blob_SystemPageSize">SystemPageSize</a></td><td>
Gets the system page size.</td></tr></table>&nbsp;
<a href="#blob-class">Back to Top</a>

## Remarks


## See Also


#### Reference
<a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />