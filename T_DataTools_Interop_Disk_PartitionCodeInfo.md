# PartitionCodeInfo Class
 

Contains the master list of all known partition types as PartitionCodeInfo objects.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />&nbsp;&nbsp;DataTools.Interop.Disk.PartitionCodeInfo<br />
**Namespace:**&nbsp;<a href="N_DataTools_Interop_Disk">DataTools.Interop.Disk</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public sealed class PartitionCodeInfo
```

**VB**<br />
``` VB
Public NotInheritable Class PartitionCodeInfo
```

The PartitionCodeInfo type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_PartitionCodeInfo_Access">Access</a></td><td>
Specifies the kind of hardware access the partition type supports.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_DataTools_Interop_Disk_PartitionCodeInfo_AllOSes">AllOSes</a></td><td>
Returns a list of all operating systems listed by the MBR partition types.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_PartitionCodeInfo_Bootability">Bootability</a></td><td>
Specifies the partition type's bootability.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_PartitionCodeInfo_Characteristics">Characteristics</a></td><td>
Specifies the partition type's characteristics.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_DataTools_Interop_Disk_PartitionCodeInfo_Codes">Codes</a></td><td>
Returns a list of all known partition types as PartitionInfo objects.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_PartitionCodeInfo_Description">Description</a></td><td>
Provides a description of the partition type.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_PartitionCodeInfo_Name">Name</a></td><td>
Provides the name of the partition type (if different than description).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_PartitionCodeInfo_Occurrence">Occurrence</a></td><td>
Partition occurrence. Describes where on the disk a partition entry could be found.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_PartitionCodeInfo_Origins">Origins</a></td><td>
Specifies the company or companies of origin.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_PartitionCodeInfo_PartitionID">PartitionID</a></td><td>
Partition byte Id.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_PartitionCodeInfo_SupporedOSes">SupporedOSes</a></td><td>
Specifies the supported operating systems.</td></tr></table>&nbsp;
<a href="#partitioncodeinfo-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DataTools_Interop_Disk_PartitionCodeInfo_FindByCode">FindByCode</a></td><td>
Finds all partition type information objects that match the specified code.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Interop_Disk_PartitionCodeInfo_ToString">ToString</a></td><td>
Converts this object into its string representation.
 (Overrides <a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#partitioncodeinfo-class">Back to Top</a>

## Remarks


## See Also


#### Reference
<a href="N_DataTools_Interop_Disk">DataTools.Interop.Disk Namespace</a><br />