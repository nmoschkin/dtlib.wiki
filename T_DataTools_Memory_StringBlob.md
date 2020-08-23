# StringBlob Class
 

StringBlob manages unmanaged arrays of strings in memory (either the LPWSTR or BSTR varierty.)


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />&nbsp;&nbsp;DataTools.Memory.StringBlob<br />
**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
[StructLayoutAttribute(LayoutKind.Sequential, CharSet = CharSet.Ansi)]
public class StringBlob : IEnumerable, ICloneable, 
	IDisposable
```

**VB**<br />
``` VB
<StructLayoutAttribute(LayoutKind.Sequential, CharSet := CharSet.Ansi)>
Public Class StringBlob
	Implements IEnumerable, ICloneable, IDisposable
```

The StringBlob type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_StringBlob__ctor">StringBlob()</a></td><td>
Creates a new empty StringBlob</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_StringBlob__ctor_2">StringBlob(String[])</a></td><td>
Creates a new StringBlob from an array of strings.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_StringBlob__ctor_1">StringBlob(Blob)</a></td><td>
Creates a new StringBlob and initialize the data with the contents of a Blob object.</td></tr></table>&nbsp;
<a href="#stringblob-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_StringBlob_BOM">BOM</a></td><td>
Gets or sets the Unicode Byte Order Mark preamble for the string collection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_StringBlob_ByteIndexOf">ByteIndexOf</a></td><td>
Returns the absolute byte offset of the string at the specified index.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_StringBlob_ByteIndices">ByteIndices</a></td><td>
Returns an array of all byte indexes for all strings in the string blob.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_StringBlob_ByteLength">ByteLength</a></td><td>
Returns the length of the buffer of the StringBlob, in bytes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_StringBlob_Count">Count</a></td><td>
Gets the count of strings.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_StringBlob_Dynamic">Dynamic</a></td><td>
Gets or sets a value indicating that the string-blob is dynamic. Dynamic string-blobs always return freshly indexed information on the number and size of strings. Additionally, the SafePtr backing object can be hot-swapped.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_StringBlob_Handle">Handle</a></td><td>
Returns the memory handle for the StringBlob</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_StringBlob_LengthAt">LengthAt</a></td><td>
Returns the length of the string at the specified index.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_StringBlob_LpWStr">LpWStr</a></td><td>
Gets or sets a value indicating that strings are stored as null-terminated strings. Otherwise, the strings are preambled with a length descriptor.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_StringBlob_SafePtr">SafePtr</a></td><td>
Gets or sets the backing SafePtr object for this StringBlob.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_StringBlob_SizeDescriptorLength">SizeDescriptorLength</a></td><td>
Gets the length, in bytes, of the size descriptor preamble. Valid values are 2, 4 and 8. A value of 0 will default to 4.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_StringBlob_SizeDescriptorType">SizeDescriptorType</a></td><td>
Returns the ordinal type of the size descriptor.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_StringBlob_StringAt">StringAt</a></td><td>
Returns the string at the specified index.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_StringBlob_Strings">Strings</a></td><td>
Returns an array of all strings in the StringBlob</td></tr></table>&nbsp;
<a href="#stringblob-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_StringBlob_AddString">AddString</a></td><td>
Add a string to the end of the collection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_StringBlob_AddStrings">AddStrings</a></td><td>
Add an array of strings to the end of the collection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_StringBlob_ChangeString">ChangeString</a></td><td>
Replace the string at the specified index with the specified string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_StringBlob_Clear">Clear</a></td><td>
Completely clear the object and free its resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_StringBlob_Dispose">Dispose()</a></td><td>
Releases all resources used by the StringBlob</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DataTools_Memory_StringBlob_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the StringBlob and optionally releases the managed resources</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_StringBlob_FromByteArray">FromByteArray</a></td><td>
Converts a byte array into a string blob, with the optional size-descriptor size.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_StringBlob_FromCharArray">FromCharArray</a></td><td>
Converts an array of characters into a StringBlob.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_StringBlob_FromStringArray">FromStringArray</a></td><td>
Creates a StringBlob from a string array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_StringBlob_GetBytes">GetBytes</a></td><td>
Returns the specified StringBlob as a byte array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_StringBlob_GetCount">GetCount</a></td><td>
Returns the current count of strings, walking the buffer, if necessary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_StringBlob_InsertAt">InsertAt</a></td><td>
Insert a string at the specified index.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_StringBlob_Refresh">Refresh</a></td><td>
Recounts the strings and updates all preamble data and metadata.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_StringBlob_RemoveAt">RemoveAt</a></td><td>
Removes the string at the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_StringBlob_SetBytes">SetBytes</a></td><td>
Sets the specified byte array into the specified StringBlob. This will overwrite the contents in the StringBlob.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_StringBlob_ToByteArray">ToByteArray</a></td><td>
Converts the StringBlob into a byte array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_StringBlob_ToCharArray">ToCharArray</a></td><td>
Converts the StringBlob into an array of characters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_StringBlob_ToFormattedString">ToFormattedString</a></td><td>
Formats the StringBlob into a single string using the specified criteria.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_StringBlob_ToString">ToString</a></td><td>
Returns a plain-text reprentation of the string blob, with no formatting.
 (Overrides <a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString" target="_blank">Object.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_StringBlob_ToStringArray">ToStringArray(StringBlob)</a></td><td>
Gets a string array for the specified StringBlob</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Memory_StringBlob_ToStringArray_1">ToStringArray(StringBlob, String[], Int32)</a></td><td>
Copies the strings from the StringBlob into the specified array starting at the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_StringBlob_Truncate">Truncate</a></td><td>
Truncate the string blob to the specified last index.</td></tr></table>&nbsp;
<a href="#stringblob-class">Back to Top</a>

## Remarks


## See Also


#### Reference
<a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />