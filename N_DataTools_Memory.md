# DataTools.Memory Namespace

## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_DataTools_Memory_Blob">Blob</a></td><td>
Exhaustive multipurpose memory manipulation class.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_DataTools_Memory_BlobConverter">BlobConverter</a></td><td /></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_DataTools_Memory_BlobHeap">BlobHeap</a></td><td>
Represents a private heap in memory for a collection of blobs.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_DataTools_Memory_BSTR">BSTR</a></td><td>
BSTR implementation</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_DataTools_Memory_ByteWorm">ByteWorm</a></td><td>
Collects a stream of bytes into a virtual collection of pieces. A deliberately light-weight class designed to be used as a player (forward and reverse.)</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_DataTools_Memory_LPWSTR">LPWSTR</a></td><td>
LPWSTR implementation</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_DataTools_Memory_SafePtr">SafePtr</a></td><td>
The SafePtr class. Drop-in replacement for IntPtr. Use anywhere you use IntPtr. Inherits from SafeHandle ... will self-dispose, if necessary.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_DataTools_Memory_StringBlob">StringBlob</a></td><td>
StringBlob manages unmanaged arrays of strings in memory (either the LPWSTR or BSTR varierty.)</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_DataTools_Memory_SwapStream">SwapStream</a></td><td>
A stream that uses a randomly-named temporary file in the current user's application data folder as a storage backing. The file is deleted when the stream is closed.</td></tr></table>

## Structures
&nbsp;<table><tr><th></th><th>Structure</th><th>Description</th></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_DataTools_Memory_MemPtr">MemPtr</a></td><td>
The MemPtr structure. Drop-in replacement for IntPtr. Use anywhere you use IntPtr. Be sure to dispose of your unmanaged resources. No garbage collection is done on this structure (because it is a structure), so all freeing of memory must be handled, in code.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_DataTools_Memory_IMemoryHeap_1">IMemoryHeap(T)</a></td><td /></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_DataTools_Memory_BlobOrdinalTypes">BlobOrdinalTypes</a></td><td>
Indicates a pure ordinal integer blob type.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_DataTools_Memory_BlobParsingMethod">BlobParsingMethod</a></td><td>
Specifies the blob parsing method to use for string content.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_DataTools_Memory_BlobTypes">BlobTypes</a></td><td>
Indicates the type of content within the blob (loosely represented).</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_DataTools_Memory_MemAllocType">MemAllocType</a></td><td>
Specifies the type of memory allocated for the given blob.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_DataTools_Memory_StringBlobFormats">StringBlobFormats</a></td><td /></tr></table>&nbsp;
