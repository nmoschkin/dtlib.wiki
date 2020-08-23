# FontCollection Class
 

A static collection of fonts returned by the <a href="M_DataTools_Interop_Desktop_FontCollection_GetFonts">GetFonts(FontFamilies, FontPitch, FontCharSet, FontWeight, Object, Object)</a> static method according to the specified criteria. If you require a list of all fonts on the system in the default character set, reference <a href="P_DataTools_Interop_Desktop_FontCollection_SystemFonts">SystemFonts</a>, instead.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />&nbsp;&nbsp;DataTools.Interop.Desktop.FontCollection<br />
**Namespace:**&nbsp;<a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public sealed class FontCollection : ICollection<FontInfo>
```

**VB**<br />
``` VB
Public NotInheritable Class FontCollection
	Implements ICollection(Of FontInfo)
```

The FontCollection type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Desktop_FontCollection_Count">Count</a></td><td>
Returns the number of items in this collection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Desktop_FontCollection_Item">Item</a></td><td>
Returns the FontInfo object at the specified index.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_DataTools_Interop_Desktop_FontCollection_SystemFonts">SystemFonts</a></td><td>
Returns a static collection of all fonts on the system in the default character set.</td></tr></table>&nbsp;
<a href="#fontcollection-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Desktop_FontCollection_Contains">Contains</a></td><td>
Indicates whether this collection contains the specified FontInfo object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Desktop_FontCollection_CopyTo">CopyTo</a></td><td>
Copies the entire collection into a compatible 1-dimensional array</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Desktop_FontCollection_GetFonts">GetFonts</a></td><td>
Gets a collection of fonts based on the specified criteria.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Desktop_FontCollection_MergeCollections">MergeCollections</a></td><td>
Merges two font collections, returning a new collection object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Desktop_FontCollection_Search">Search</a></td><td>
Search for fonts whose names contain the specified string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Desktop_FontCollection_Sort">Sort</a></td><td>
Sort this collection by the given property and sort order.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#fontcollection-class">Back to Top</a>

## Explicit Interface Implementations
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DataTools_Interop_Desktop_FontCollection_System_Collections_Generic_ICollection{DataTools_Interop_Desktop_FontInfo}_Add">ICollection(FontInfo).Add</a></td><td /></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DataTools_Interop_Desktop_FontCollection_System_Collections_Generic_ICollection{DataTools_Interop_Desktop_FontInfo}_Clear">ICollection(FontInfo).Clear</a></td><td /></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DataTools_Interop_Desktop_FontCollection_System_Collections_IEnumerable_GetEnumerator">IEnumerable.GetEnumerator</a></td><td /></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private property](media/privproperty.gif "Private property")</td><td><a href="P_DataTools_Interop_Desktop_FontCollection_System_Collections_Generic_ICollection{DataTools_Interop_Desktop_FontInfo}_IsReadOnly">ICollection(FontInfo).IsReadOnly</a></td><td /></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DataTools_Interop_Desktop_FontCollection_System_Collections_Generic_ICollection{DataTools_Interop_Desktop_FontInfo}_Remove">ICollection(FontInfo).Remove</a></td><td /></tr></table>&nbsp;
<a href="#fontcollection-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop Namespace</a><br />