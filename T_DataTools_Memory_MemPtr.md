# MemPtr Structure
 

The MemPtr structure. Drop-in replacement for IntPtr. Use anywhere you use IntPtr. Be sure to dispose of your unmanaged resources. No garbage collection is done on this structure (because it is a structure), so all freeing of memory must be handled, in code.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public struct MemPtr : IDisposable, ICloneable, 
	IEnumerable<byte>, IEnumerable<char>, IEquatable<MemPtr>, 
	IEquatable<IntPtr>, IEquatable<UIntPtr>
```

**VB**<br />
``` VB
Public Structure MemPtr
	Implements IDisposable, ICloneable, IEnumerable(Of Byte), 
	IEnumerable(Of Char), IEquatable(Of MemPtr), IEquatable(Of IntPtr), 
	IEquatable(Of UIntPtr)
```

The MemPtr type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr__ctor">MemPtr(Int32)</a></td><td>
Initialize a new instance of this structure and allocate a memory block of the specified size.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr__ctor_1">MemPtr(Int64)</a></td><td>
Initialize a new instance of this structure and allocate a memory block of the specified size.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr__ctor_2">MemPtr(IntPtr)</a></td><td>
Initialize a new instance of this structure with the specified memory pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr__ctor_3">MemPtr(UIntPtr)</a></td><td>
Initialize a new instance of this structure with the specified memory pointer.</td></tr></table>&nbsp;
<a href="#memptr-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_MemPtr_ByteAt">ByteAt</a></td><td>
Retrieves or sets an individual byte at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_MemPtr_CharAt">CharAt</a></td><td>
Retrieves or sets an individual Unicode character at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_MemPtr_CharAtAbsolute">CharAtAbsolute</a></td><td>
Retrieves or sets an individual Unicode character at the specified byte position in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_MemPtr_DecimalAt">DecimalAt</a></td><td>
Retrieves or sets an individual Decimal at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_MemPtr_DecimalAtAbsolute">DecimalAtAbsolute</a></td><td>
Retrieves or sets an individual Decimal at the specified byte position in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_MemPtr_DoubleAt">DoubleAt</a></td><td>
Retrieves or sets an individual Double at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_MemPtr_DoubleAtAbsolute">DoubleAtAbsolute</a></td><td>
Retrieves or sets an individual Double at the specified byte position in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_MemPtr_GuidAt">GuidAt</a></td><td>
Retrieves or sets an individual GUID structure at the specified index in the buffer treated as an array of GUIDs.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_MemPtr_GuidAtAbsolute">GuidAtAbsolute</a></td><td>
Retrieves or sets an individual GUID structure at the specified absolute byte index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_MemPtr_Handle">Handle</a></td><td>
Gets or sets the pointer to the memory block.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_MemPtr_IntegerAt">IntegerAt</a></td><td>
Retrieves or sets an individual Integer at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_MemPtr_IntegerAtAbsolute">IntegerAtAbsolute</a></td><td>
Retrieves or sets an individual Integer at the specified byte position in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_MemPtr_LongAt">LongAt</a></td><td>
Retrieves or sets an individual Long at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_MemPtr_LongAtAbsolute">LongAtAbsolute</a></td><td>
Retrieves or sets an individual Long at the specified byte position in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_MemPtr_SByteAt">SByteAt</a></td><td>
Retrieves or sets an individual signed byte at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_MemPtr_ShortAt">ShortAt</a></td><td>
Retrieves or sets an individual Short at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_MemPtr_ShortAtAbsolute">ShortAtAbsolute</a></td><td>
Retrieves or sets an individual Short at the specified byte position in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_MemPtr_SingleAt">SingleAt</a></td><td>
Retrieves or sets an individual Single at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_MemPtr_SingleAtAbsolute">SingleAtAbsolute</a></td><td>
Retrieves or sets an individual Single at the specified byte position in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_MemPtr_StringIndirectAt">StringIndirectAt</a></td><td>
Returns a string from a pointer stored at a memory location in this object's pointer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_MemPtr_UIntegerAt">UIntegerAt</a></td><td>
Retrieves or sets an individual UInteger at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_MemPtr_UIntegerAtAbsolute">UIntegerAtAbsolute</a></td><td>
Retrieves or sets an individual UInteger at the specified byte position in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_MemPtr_ULongAt">ULongAt</a></td><td>
Retrieves or sets an individual ULong at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_MemPtr_ULongAtAbsolute">ULongAtAbsolute</a></td><td>
Retrieves or sets an individual ULong at the specified byte position in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_MemPtr_UShortAt">UShortAt</a></td><td>
Retrieves or sets an individual UShort at the specified logical index in the buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_MemPtr_UShortAtAbsolute">UShortAtAbsolute</a></td><td>
Retrieves or sets an individual UShort at the specified byte position in the buffer.</td></tr></table>&nbsp;
<a href="#memptr-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_AlignedAlloc">AlignedAlloc</a></td><td>
Allocates memory aligned to a particular byte boundary. Memory allocated in this way must be freed with AlignedFree()</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_AlignedFree">AlignedFree</a></td><td>
Frees a previously allocated block of aligned memory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_Alloc">Alloc(Int64)</a></td><td>
Allocate a block of memory on the process heap.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_Alloc_1">Alloc(Int64, Boolean)</a></td><td>
Allocate a block of memory on the process heap.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_Alloc_2">Alloc(Int64, Boolean, Nullable(IntPtr), Boolean)</a></td><td>
Allocate a block of memory on a heap (typically the process heap).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_AllocZero">AllocZero</a></td><td>
(Deprecated) Allocate a block of memory and set its contents to zero.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_BSTR">BSTR</a></td><td>
Returns the results of the buffer as if it were a BSTR type String.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_CalculateCrc32">CalculateCrc32()</a></td><td>
Calculate the CRC 32 for the block of memory represented by this structure.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_CalculateCrc32_1">CalculateCrc32(Int32)</a></td><td>
Calculate the CRC 32 for the block of memory represented by this structure.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_CalculateCrc32_2">CalculateCrc32(IntPtr)</a></td><td>
Calculate the CRC 32 for the block of memory represented by this structure.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_CalculateCrc32_3">CalculateCrc32(IntPtr, Int32)</a></td><td>
Calculate the CRC 32 for the block of memory represented by this structure.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_Clone">Clone</a></td><td>
Creates an exact copy of the memory associated with this pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_Consume">Consume</a></td><td>
Consumes the buffer in both directions from specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_ConsumeChar">ConsumeChar</a></td><td>
Consumes the buffer in both directions from specified character index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_CopyFrom">CopyFrom</a></td><td>
Copies memory from another memory pointer into this one. If this one is not yet allocated, it will automatically be allocated to the size specified.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_CopyTo">CopyTo</a></td><td>
Copies memory from this memory pointer into the pointer specified.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_CoTaskMemFree">CoTaskMemFree</a></td><td>
Frees a block of memory previously allocated by COM.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_Delete">Delete</a></td><td>
Delete the memory from the specified index. Calls PullIn.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_DeleteChar">DeleteChar</a></td><td>
Delete the memory from the specified character index. Calls PullIn.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_Dispose">Dispose</a></td><td>
Free all unmanaged resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_Free_1">Free(GCHandle)</a></td><td>
Frees the GCHandle and disassociates the internal pointer from the address of the pinned object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_Free">Free(Boolean, Nullable(IntPtr))</a></td><td>
Frees a previously allocated block of memory on the task heap.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_FromBlittableStructArray__1">FromBlittableStructArray(T)</a></td><td>
Copies a blittable structure array into the buffer, initializing a new buffer, if necessary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_FromBlittableStructArrayAt__1">FromBlittableStructArrayAt(T)</a></td><td>
Copies a blittable structure array into the buffer at the specified index, initializing a new buffer, if necessary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_FromStruct__1">FromStruct(T)</a></td><td>
Sets the contents of a structure into an unmanaged pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_FromStructAt__1">FromStructAt(T)</a></td><td>
Sets the contents of a structure into a memory buffer at the specified byte index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.valuetype.gethashcode#System_ValueType_GetHashCode" target="_blank">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.valuetype" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_GlobalFree">GlobalFree</a></td><td>
Frees a previously allocated block of memory on the task heap with GlobalFree()</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_GrabAsciiString">GrabAsciiString(IntPtr)</a></td><td>
Grabs a null-terminated ASCII string from a position relative to the memory pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_GrabAsciiString_1">GrabAsciiString(IntPtr, Int32)</a></td><td>
Grabs a null-terminated ASCII string from a position relative to the memory pointer with the exact specified length. No null-termination checking is performed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_GrabBytes">GrabBytes(IntPtr, Int32)</a></td><td>
Get an array of bytes at the specified position of the specified length.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_GrabBytes_1">GrabBytes(IntPtr, Int32, Byte[])</a></td><td>
Get an array of bytes at the specified position of the specified length.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_GrabBytes_2">GrabBytes(IntPtr, Int32, Byte[], Int32)</a></td><td>
Get an array of bytes at the specified position of the specified length.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_GrabSBytes">GrabSBytes</a></td><td>
Get an array of sbytes at the specified position of the specified length.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_GrabString">GrabString(IntPtr)</a></td><td>
Grabs a null-terminated Unicode string from a position relative to the memory pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_GrabString_1">GrabString(IntPtr, Int32)</a></td><td>
Grabs a null-terminated Unicode string from a position relative to the memory pointer with the exact specified length. No null-termination checking is performed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_GrabStringArray">GrabStringArray</a></td><td>
Grabs a null-terminated Unicode string array (MULTISZ) from a position relative to the memory pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_GrabStringFromPointerAt">GrabStringFromPointerAt</a></td><td>
Grabs a null-terminated Unicode string from a pointer at a the specified position, in an array of pointers, relative to the memory pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_GrabStringFromPointerAtAbsolute">GrabStringFromPointerAtAbsolute</a></td><td>
Grabs a null-terminated Unicode string from a pointer at a the specified position relative to the memory pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_GrabUtf8String">GrabUtf8String(IntPtr)</a></td><td>
Grabs a null-terminated UTF-8 string from a position relative to the memory pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_GrabUtf8String_1">GrabUtf8String(IntPtr, Int32)</a></td><td>
Grabs a null-terminated UTF8 string from a position relative to the memory pointer with the exact specified length. No null-termination checking is performed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_Insert">Insert(Int64, Byte[], Boolean)</a></td><td>
Inserts the specified bytes at the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_Insert_1">Insert(Int64, Char[], Boolean)</a></td><td>
Inserts the specified characters at the specified character index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_Length">Length</a></td><td>
Gets the length, in bytes, of the memory block.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_LocalFree">LocalFree</a></td><td>
Frees a previously allocated block of memory on the task heap with LocalFree()</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_LpwStr">LpwStr</a></td><td>
Returns the contents of this buffer as a string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_NetAlloc">NetAlloc</a></td><td>
Allocate a network API compatible memory buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_NetFree">NetFree</a></td><td>
Free a network API compatible memory buffer previously allocated with NetAlloc.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_Part">Part</a></td><td>
Parts the string in both directions from index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_Pin">Pin</a></td><td>
Pin an object, associate the MemPtr with the address of the pinned object and return the GCHandle.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_PullIn">PullIn</a></td><td>
Pulls the data in from the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_PullInChar">PullInChar</a></td><td>
Pulls the data in from the specified character index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_PushOut">PushOut</a></td><td>
Extend the buffer from the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_PushOutChar">PushOutChar</a></td><td>
Extend the buffer from the specified character index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_ReAlloc">ReAlloc</a></td><td>
Reallocate a block of memory to a different size on the task heap.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_Reverse">Reverse</a></td><td>
Reverses the entire memory pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_SetBytes">SetBytes</a></td><td>
Sets the memory at the specified index to the specified byte array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_SetIntegral">SetIntegral</a></td><td>
Set the buffer with the specified supported primitive object</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_SetLength">SetLength</a></td><td>
Sets the length of the memory block.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_SetString">SetString(IntPtr, String)</a></td><td>
Sets the memory at the specified byte index to the specified string. A null termination character is appended to the string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_SetString_1">SetString(IntPtr, String, Encoding)</a></td><td>
Sets the memory at the specified byte index to the specified string using the optional specified encoding. A null termination character is appended to the string before the encoding conversion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_SetStringAtPointer">SetStringAtPointer</a></td><td>
Sets a buffer referenced by the memory at the specified byte index to the specified string. A null termination character is appended to the string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_SetStringAtPointerIndex">SetStringAtPointerIndex</a></td><td>
Sets a buffer referenced by the memory at the specified handle index to the specified string. A null termination character is appended to the string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_Slide">Slide</a></td><td>
Slides a block of memory toward the beginning or toward the end of the memory buffer, moving the memory around it to the other side.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_SlideChar">SlideChar</a></td><td>
Slides a block of memory as Unicode characters toward the beginning or toward the end of the buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_StrLen">StrLen</a></td><td>
Returns the length of a null-terminated Unicode string at the specified byteIndex.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_ToBlittableStructArray__1">ToBlittableStructArray(T)</a></td><td>
Copies the contents of the buffer into a blittable structure array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_ToBlittableStructArrayAt__1">ToBlittableStructArrayAt(T)</a></td><td>
Copies the contents of the buffer at the specified index into a blittable structure array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_ToString">ToString</a></td><td>
Copies the memory pointer into a string and returns the value.
 (Overrides <a href="https://docs.microsoft.com/dotnet/api/system.valuetype.tostring#System_ValueType_ToString" target="_blank">ValueType.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_ToStruct__1">ToStruct(T)</a></td><td>
Converts the contents of an unmanaged pointer into a structure.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_ToStructAt__1">ToStructAt(T)</a></td><td>
Converts the contents of an unmanaged pointer at the specified byte index into a structure.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_Validate">Validate</a></td><td>
Validates whether the pointer referenced by this structure points to a valid and accessible block of memory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_VirtualAlloc">VirtualAlloc</a></td><td>
Allocates a region of virtual memory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_VirtualFree">VirtualFree</a></td><td>
Frees a region of memory previously allocated with VirtualAlloc.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_VirtualLength">VirtualLength</a></td><td>
Returns the size of a region of virtual memory previously allocated with VirtualAlloc.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_MemPtr_ZeroMemory">ZeroMemory</a></td><td>
Set all bytes in the buffer to zero at the optional index with the optional length.</td></tr></table>&nbsp;
<a href="#memptr-structure">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DataTools_Memory_MemPtr_Empty">Empty</a></td><td>
Returns a null pointer.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DataTools_Memory_MemPtr_InvalidHandle">InvalidHandle</a></td><td>
Returns INVALID_HANDLE_VALUE (-1)</td></tr></table>&nbsp;
<a href="#memptr-structure">Back to Top</a>

## Remarks


## See Also


#### Reference
<a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />