# SwapStream Class
 

A stream that uses a randomly-named temporary file in the current user's application data folder as a storage backing. The file is deleted when the stream is closed.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://docs.microsoft.com/dotnet/api/system.io.stream" target="_blank">System.IO.Stream</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">System.IO.FileStream</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DataTools.Memory.SwapStream<br />
**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public class SwapStream : FileStream
```

**VB**<br />
``` VB
Public Class SwapStream
	Inherits FileStream
```

The SwapStream type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SwapStream__ctor">SwapStream()</a></td><td>
Create a new swap file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SwapStream__ctor_1">SwapStream(Byte[], Boolean)</a></td><td>
Create a new swap file and initialize it with the provided data.</td></tr></table>&nbsp;
<a href="#swapstream-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.canread#System_IO_FileStream_CanRead" target="_blank">CanRead</a></td><td>
Gets a value indicating whether the current stream supports reading.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.canseek#System_IO_FileStream_CanSeek" target="_blank">CanSeek</a></td><td>
Gets a value indicating whether the current stream supports seeking.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.stream.cantimeout#System_IO_Stream_CanTimeout" target="_blank">CanTimeout</a></td><td>
Gets a value that determines whether the current stream can time out.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.stream" target="_blank">Stream</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.canwrite#System_IO_FileStream_CanWrite" target="_blank">CanWrite</a></td><td>
Gets a value indicating whether the current stream supports writing.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.handle#System_IO_FileStream_Handle" target="_blank">Handle</a></td><td> **Obsolete. **
Gets the operating system file handle for the file that the current `FileStream` object encapsulates.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.isasync#System_IO_FileStream_IsAsync" target="_blank">IsAsync</a></td><td>
Gets a value indicating whether the `FileStream` was opened asynchronously or synchronously.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.length#System_IO_FileStream_Length" target="_blank">Length</a></td><td>
Gets the length in bytes of the stream.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.name#System_IO_FileStream_Name" target="_blank">Name</a></td><td>
Gets the name of the `FileStream` that was passed to the constructor.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.position#System_IO_FileStream_Position" target="_blank">Position</a></td><td>
Gets or sets the current position of this stream.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.stream.readtimeout#System_IO_Stream_ReadTimeout" target="_blank">ReadTimeout</a></td><td>
Gets or sets a value, in miliseconds, that determines how long the stream will attempt to read before timing out.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.stream" target="_blank">Stream</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.safefilehandle#System_IO_FileStream_SafeFileHandle" target="_blank">SafeFileHandle</a></td><td>
Gets a <a href="https://docs.microsoft.com/dotnet/api/microsoft.win32.safehandles.safefilehandle" target="_blank">SafeFileHandle</a> object that represents the operating system file handle for the file that the current <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a> object encapsulates.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.stream.writetimeout#System_IO_Stream_WriteTimeout" target="_blank">WriteTimeout</a></td><td>
Gets or sets a value, in miliseconds, that determines how long the stream will attempt to write before timing out.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.stream" target="_blank">Stream</a>.)</td></tr></table>&nbsp;
<a href="#swapstream-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.beginread#System_IO_FileStream_BeginRead_System_Byte___System_Int32_System_Int32_System_AsyncCallback_System_Object_" target="_blank">BeginRead</a></td><td>
Begins an asynchronous read operation. (Consider using <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.readasync#System_IO_FileStream_ReadAsync_System_Byte___System_Int32_System_Int32_System_Threading_CancellationToken_" target="_blank">ReadAsync(Byte[], Int32, Int32, CancellationToken)</a> instead; see the Remarks section.)
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.beginwrite#System_IO_FileStream_BeginWrite_System_Byte___System_Int32_System_Int32_System_AsyncCallback_System_Object_" target="_blank">BeginWrite</a></td><td>
Begins an asynchronous write operation. (Consider using <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.writeasync#System_IO_FileStream_WriteAsync_System_Byte___System_Int32_System_Int32_System_Threading_CancellationToken_" target="_blank">WriteAsync(Byte[], Int32, Int32, CancellationToken)</a> instead; see the Remarks section.)
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_SwapStream_Close">Close</a></td><td>
Close the stream and delete the swap file.
 (Overrides <a href="https://docs.microsoft.com/dotnet/api/system.io.stream.close#System_IO_Stream_Close" target="_blank">Stream.Close()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.stream.copyto#System_IO_Stream_CopyTo_System_IO_Stream_" target="_blank">CopyTo(Stream)</a></td><td>
Reads the bytes from the current stream and writes them to another stream.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.stream" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.stream.copyto#System_IO_Stream_CopyTo_System_IO_Stream_System_Int32_" target="_blank">CopyTo(Stream, Int32)</a></td><td>
Reads the bytes from the current stream and writes them to another stream, using a specified buffer size.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.stream" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.stream.copytoasync#System_IO_Stream_CopyToAsync_System_IO_Stream_" target="_blank">CopyToAsync(Stream)</a></td><td>
Asynchronously reads the bytes from the current stream and writes them to another stream.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.stream" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.stream.copytoasync#System_IO_Stream_CopyToAsync_System_IO_Stream_System_Int32_" target="_blank">CopyToAsync(Stream, Int32)</a></td><td>
Asynchronously reads the bytes from the current stream and writes them to another stream, using a specified buffer size.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.stream" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.stream.copytoasync#System_IO_Stream_CopyToAsync_System_IO_Stream_System_Int32_System_Threading_CancellationToken_" target="_blank">CopyToAsync(Stream, Int32, CancellationToken)</a></td><td>
Asynchronously reads the bytes from the current stream and writes them to another stream, using a specified buffer size and cancellation token.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.stream" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.createobjref#System_MarshalByRefObject_CreateObjRef_System_Type_" target="_blank">CreateObjRef</a></td><td>
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.stream.createwaithandle#System_IO_Stream_CreateWaitHandle" target="_blank">CreateWaitHandle</a></td><td> **Obsolete. **
Allocates a <a href="https://docs.microsoft.com/dotnet/api/system.threading.waithandle" target="_blank">WaitHandle</a> object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.stream" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.stream.dispose#System_IO_Stream_Dispose" target="_blank">Dispose()</a></td><td>
Releases all resources used by the <a href="https://docs.microsoft.com/dotnet/api/system.io.stream" target="_blank">Stream</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.stream" target="_blank">Stream</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DataTools_Memory_SwapStream_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the SwapStream and optionally releases the managed resources
 (Overrides <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.dispose#System_IO_FileStream_Dispose_System_Boolean_" target="_blank">FileStream.Dispose(Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.endread#System_IO_FileStream_EndRead_System_IAsyncResult_" target="_blank">EndRead</a></td><td>
Waits for the pending asynchronous read operation to complete. (Consider using <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.readasync#System_IO_FileStream_ReadAsync_System_Byte___System_Int32_System_Int32_System_Threading_CancellationToken_" target="_blank">ReadAsync(Byte[], Int32, Int32, CancellationToken)</a> instead; see the Remarks section.)
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.endwrite#System_IO_FileStream_EndWrite_System_IAsyncResult_" target="_blank">EndWrite</a></td><td>
Ends an asynchronous write operation and blocks until the I/O operation is complete. (Consider using <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.writeasync#System_IO_FileStream_WriteAsync_System_Byte___System_Int32_System_Int32_System_Threading_CancellationToken_" target="_blank">WriteAsync(Byte[], Int32, Int32, CancellationToken)</a> instead; see the Remarks section.)
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.finalize#System_IO_FileStream_Finalize" target="_blank">Finalize</a></td><td>
Ensures that resources are freed and other cleanup operations are performed when the garbage collector reclaims the `FileStream`.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.flush#System_IO_FileStream_Flush" target="_blank">Flush()</a></td><td>
Clears buffers for this stream and causes any buffered data to be written to the file.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.flush#System_IO_FileStream_Flush_System_Boolean_" target="_blank">Flush(Boolean)</a></td><td>
Clears buffers for this stream and causes any buffered data to be written to the file, and also clears all intermediate file buffers.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.stream.flushasync#System_IO_Stream_FlushAsync" target="_blank">FlushAsync()</a></td><td>
Asynchronously clears all buffers for this stream and causes any buffered data to be written to the underlying device.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.stream" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.flushasync#System_IO_FileStream_FlushAsync_System_Threading_CancellationToken_" target="_blank">FlushAsync(CancellationToken)</a></td><td>
Asynchronously clears all buffers for this stream, causes any buffered data to be written to the underlying device, and monitors cancellation requests.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.getaccesscontrol#System_IO_FileStream_GetAccessControl" target="_blank">GetAccessControl</a></td><td>
Gets a <a href="https://docs.microsoft.com/dotnet/api/system.security.accesscontrol.filesecurity" target="_blank">FileSecurity</a> object that encapsulates the access control list (ACL) entries for the file described by the current <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a> object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.getlifetimeservice#System_MarshalByRefObject_GetLifetimeService" target="_blank">GetLifetimeService</a></td><td>
Retrieves the current lifetime service object that controls the lifetime policy for this instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.initializelifetimeservice#System_MarshalByRefObject_InitializeLifetimeService" target="_blank">InitializeLifetimeService</a></td><td>
Obtains a lifetime service object to control the lifetime policy for this instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.lock#System_IO_FileStream_Lock_System_Int64_System_Int64_" target="_blank">Lock</a></td><td>
Prevents other processes from reading from or writing to the <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone" target="_blank">MemberwiseClone()</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.memberwiseclone#System_MarshalByRefObject_MemberwiseClone_System_Boolean_" target="_blank">MemberwiseClone(Boolean)</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject" target="_blank">MarshalByRefObject</a> object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.stream.objectinvariant#System_IO_Stream_ObjectInvariant" target="_blank">ObjectInvariant</a></td><td> **Obsolete. **
Provides support for a <a href="https://docs.microsoft.com/dotnet/api/system.diagnostics.contracts.contract" target="_blank">Contract</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.stream" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.read#System_IO_FileStream_Read_System_Byte___System_Int32_System_Int32_" target="_blank">Read</a></td><td>
Reads a block of bytes from the stream and writes the data in a given buffer.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.stream.readasync#System_IO_Stream_ReadAsync_System_Byte___System_Int32_System_Int32_" target="_blank">ReadAsync(Byte[], Int32, Int32)</a></td><td>
Asynchronously reads a sequence of bytes from the current stream and advances the position within the stream by the number of bytes read.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.stream" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.readasync#System_IO_FileStream_ReadAsync_System_Byte___System_Int32_System_Int32_System_Threading_CancellationToken_" target="_blank">ReadAsync(Byte[], Int32, Int32, CancellationToken)</a></td><td>
Asynchronously reads a sequence of bytes from the current stream, advances the position within the stream by the number of bytes read, and monitors cancellation requests.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.readbyte#System_IO_FileStream_ReadByte" target="_blank">ReadByte</a></td><td>
Reads a byte from the file and advances the read position one byte.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.seek#System_IO_FileStream_Seek_System_Int64_System_IO_SeekOrigin_" target="_blank">Seek</a></td><td>
Sets the current position of this stream to the given value.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.setaccesscontrol#System_IO_FileStream_SetAccessControl_System_Security_AccessControl_FileSecurity_" target="_blank">SetAccessControl</a></td><td>
Applies access control list (ACL) entries described by a <a href="https://docs.microsoft.com/dotnet/api/system.security.accesscontrol.filesecurity" target="_blank">FileSecurity</a> object to the file described by the current <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a> object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.setlength#System_IO_FileStream_SetLength_System_Int64_" target="_blank">SetLength</a></td><td>
Sets the length of this stream to the given value.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.unlock#System_IO_FileStream_Unlock_System_Int64_System_Int64_" target="_blank">Unlock</a></td><td>
Allows access by other processes to all or part of a file that was previously locked.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.write#System_IO_FileStream_Write_System_Byte___System_Int32_System_Int32_" target="_blank">Write</a></td><td>
Writes a block of bytes to the file stream.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.stream.writeasync#System_IO_Stream_WriteAsync_System_Byte___System_Int32_System_Int32_" target="_blank">WriteAsync(Byte[], Int32, Int32)</a></td><td>
Asynchronously writes a sequence of bytes to the current stream and advances the current position within this stream by the number of bytes written.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.stream" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.writeasync#System_IO_FileStream_WriteAsync_System_Byte___System_Int32_System_Int32_System_Threading_CancellationToken_" target="_blank">WriteAsync(Byte[], Int32, Int32, CancellationToken)</a></td><td>
Asynchronously writes a sequence of bytes to the current stream, advances the current position within this stream by the number of bytes written, and monitors cancellation requests.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.io.filestream.writebyte#System_IO_FileStream_WriteByte_System_Byte_" target="_blank">WriteByte</a></td><td>
Writes a byte to the current position in the file stream.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.io.filestream" target="_blank">FileStream</a>.)</td></tr></table>&nbsp;
<a href="#swapstream-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />