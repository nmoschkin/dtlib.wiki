# HardwareCollection Class
 

Encapsulates a hierarchical representation of all visible devices on the system.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1" target="_blank">System.Collections.ObjectModel.Collection</a>(<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.observablecollection-1" target="_blank">System.Collections.ObjectModel.ObservableCollection</a>(<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DataTools.Interop.HardwareCollection<br />
**Namespace:**&nbsp;<a href="N_DataTools_Interop">DataTools.Interop</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public class HardwareCollection : ObservableCollection<Object>
```

**VB**<br />
``` VB
Public Class HardwareCollection
	Inherits ObservableCollection(Of Object)
```

The HardwareCollection type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_HardwareCollection__ctor">HardwareCollection</a></td><td>
Initializes a new instance of the HardwareCollection class</td></tr></table>&nbsp;
<a href="#hardwarecollection-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_HardwareCollection_ClassIcon">ClassIcon</a></td><td>
Returns the class icon associated with this device collection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1.count#System_Collections_ObjectModel_Collection_1_Count" target="_blank">Count</a></td><td>
Gets the number of elements actually contained in the <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1" target="_blank">Collection(T)</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1" target="_blank">Collection</a>(<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>).)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_HardwareCollection_Description">Description</a></td><td>
Returns the class description associated with this device collection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_HardwareCollection_DeviceClass">DeviceClass</a></td><td>
Returns the class device enumeration for this device collection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1.item#System_Collections_ObjectModel_Collection_1_Item_System_Int32_" target="_blank">Item</a></td><td>
Gets or sets the element at the specified index.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1" target="_blank">Collection</a>(<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>).)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1.items#System_Collections_ObjectModel_Collection_1_Items" target="_blank">Items</a></td><td>
Gets a <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ilist-1" target="_blank">IList(T)</a> wrapper around the <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1" target="_blank">Collection(T)</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1" target="_blank">Collection</a>(<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>).)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_HardwareCollection_LinkedChildren">LinkedChildren</a></td><td>
For hierarchical compatibility, returns the members of this collection instance.</td></tr></table>&nbsp;
<a href="#hardwarecollection-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1.add#System_Collections_ObjectModel_Collection_1_Add__0_" target="_blank">Add</a></td><td>
Adds an object to the end of the <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1" target="_blank">Collection(T)</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1" target="_blank">Collection</a>(<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>).)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.observablecollection-1.blockreentrancy#System_Collections_ObjectModel_ObservableCollection_1_BlockReentrancy" target="_blank">BlockReentrancy</a></td><td>
Disallows reentrant attempts to change this collection.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.observablecollection-1" target="_blank">ObservableCollection</a>(<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>).)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.observablecollection-1.checkreentrancy#System_Collections_ObjectModel_ObservableCollection_1_CheckReentrancy" target="_blank">CheckReentrancy</a></td><td>
Checks for reentrant attempts to change this collection.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.observablecollection-1" target="_blank">ObservableCollection</a>(<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1.clear#System_Collections_ObjectModel_Collection_1_Clear" target="_blank">Clear</a></td><td>
Removes all elements from the <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1" target="_blank">Collection(T)</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1" target="_blank">Collection</a>(<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>).)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.observablecollection-1.clearitems#System_Collections_ObjectModel_ObservableCollection_1_ClearItems" target="_blank">ClearItems</a></td><td>
Removes all items from the collection.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.observablecollection-1" target="_blank">ObservableCollection</a>(<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1.contains#System_Collections_ObjectModel_Collection_1_Contains__0_" target="_blank">Contains</a></td><td>
Determines whether an element is in the <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1" target="_blank">Collection(T)</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1" target="_blank">Collection</a>(<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1.copyto#System_Collections_ObjectModel_Collection_1_CopyTo__0___System_Int32_" target="_blank">CopyTo</a></td><td>
Copies the entire <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1" target="_blank">Collection(T)</a> to a compatible one-dimensional <a href="https://docs.microsoft.com/dotnet/api/system.array" target="_blank">Array</a>, starting at the specified index of the target array.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1" target="_blank">Collection</a>(<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_HardwareCollection_CreateComputerHierarchy">CreateComputerHierarchy</a></td><td>
Enumerates all computer devices on the system and creates a coherent hierarchy divided into device class sections.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1.getenumerator#System_Collections_ObjectModel_Collection_1_GetEnumerator" target="_blank">GetEnumerator</a></td><td>
Returns an enumerator that iterates through the <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1" target="_blank">Collection(T)</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1" target="_blank">Collection</a>(<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1.indexof#System_Collections_ObjectModel_Collection_1_IndexOf__0_" target="_blank">IndexOf</a></td><td>
Searches for the specified object and returns the zero-based index of the first occurrence within the entire <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1" target="_blank">Collection(T)</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1" target="_blank">Collection</a>(<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1.insert#System_Collections_ObjectModel_Collection_1_Insert_System_Int32__0_" target="_blank">Insert</a></td><td>
Inserts an element into the <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1" target="_blank">Collection(T)</a> at the specified index.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1" target="_blank">Collection</a>(<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>).)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.observablecollection-1.insertitem#System_Collections_ObjectModel_ObservableCollection_1_InsertItem_System_Int32__0_" target="_blank">InsertItem</a></td><td>
Inserts an item into the collection at the specified index.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.observablecollection-1" target="_blank">ObservableCollection</a>(<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>).)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.observablecollection-1.move#System_Collections_ObjectModel_ObservableCollection_1_Move_System_Int32_System_Int32_" target="_blank">Move</a></td><td>
Moves the item at the specified index to a new location in the collection.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.observablecollection-1" target="_blank">ObservableCollection</a>(<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>).)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.observablecollection-1.moveitem#System_Collections_ObjectModel_ObservableCollection_1_MoveItem_System_Int32_System_Int32_" target="_blank">MoveItem</a></td><td>
Moves the item at the specified index to a new location in the collection.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.observablecollection-1" target="_blank">ObservableCollection</a>(<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>).)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.observablecollection-1.oncollectionchanged#System_Collections_ObjectModel_ObservableCollection_1_OnCollectionChanged_System_Collections_Specialized_NotifyCollectionChangedEventArgs_" target="_blank">OnCollectionChanged</a></td><td>
Raises the <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.observablecollection-1.collectionchanged" target="_blank">CollectionChanged</a> event with the provided arguments.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.observablecollection-1" target="_blank">ObservableCollection</a>(<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>).)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.observablecollection-1.onpropertychanged#System_Collections_ObjectModel_ObservableCollection_1_OnPropertyChanged_System_ComponentModel_PropertyChangedEventArgs_" target="_blank">OnPropertyChanged</a></td><td>
Raises the <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.observablecollection-1.propertychanged" target="_blank">PropertyChanged</a> event with the provided arguments.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.observablecollection-1" target="_blank">ObservableCollection</a>(<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1.remove#System_Collections_ObjectModel_Collection_1_Remove__0_" target="_blank">Remove</a></td><td>
Removes the first occurrence of a specific object from the <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1" target="_blank">Collection(T)</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1" target="_blank">Collection</a>(<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1.removeat#System_Collections_ObjectModel_Collection_1_RemoveAt_System_Int32_" target="_blank">RemoveAt</a></td><td>
Removes the element at the specified index of the <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1" target="_blank">Collection(T)</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1" target="_blank">Collection</a>(<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>).)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.observablecollection-1.removeitem#System_Collections_ObjectModel_ObservableCollection_1_RemoveItem_System_Int32_" target="_blank">RemoveItem</a></td><td>
Removes the item at the specified index of the collection.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.observablecollection-1" target="_blank">ObservableCollection</a>(<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>).)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.observablecollection-1.setitem#System_Collections_ObjectModel_ObservableCollection_1_SetItem_System_Int32__0_" target="_blank">SetItem</a></td><td>
Replaces the element at the specified index.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.observablecollection-1" target="_blank">ObservableCollection</a>(<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#hardwarecollection-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.observablecollection-1.collectionchanged" target="_blank">CollectionChanged</a></td><td>
Occurs when an item is added, removed, changed, moved, or the entire list is refreshed.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.observablecollection-1" target="_blank">ObservableCollection</a>(<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>).)</td></tr><tr><td>![Protected event](media/protevent.gif "Protected event")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.observablecollection-1.propertychanged" target="_blank">PropertyChanged</a></td><td>
Occurs when a property value changes.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.observablecollection-1" target="_blank">ObservableCollection</a>(<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>).)</td></tr></table>&nbsp;
<a href="#hardwarecollection-class">Back to Top</a>

## Remarks


## See Also


#### Reference
<a href="N_DataTools_Interop">DataTools.Interop Namespace</a><br />