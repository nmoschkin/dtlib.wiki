# Blob Properties
 

The <a href="T_DataTools_Memory_Blob">Blob</a> type exposes the following members.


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
<a href="#blob-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_DataTools_Memory_Blob">Blob Class</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />