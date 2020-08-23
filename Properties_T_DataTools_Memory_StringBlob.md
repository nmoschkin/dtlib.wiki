# StringBlob Properties
 

The <a href="T_DataTools_Memory_StringBlob">StringBlob</a> type exposes the following members.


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
<a href="#stringblob-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_DataTools_Memory_StringBlob">StringBlob Class</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />