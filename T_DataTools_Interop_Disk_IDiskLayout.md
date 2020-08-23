# IDiskLayout Interface
 

Represents the partition configuration for an entire disk device.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Disk">DataTools.Interop.Disk</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public interface IDiskLayout : IEnumerable<IDiskPartition>
```

**VB**<br />
``` VB
Public Interface IDiskLayout
	Inherits IEnumerable(Of IDiskPartition)
```

The IDiskLayout type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_IDiskLayout_Count">Count</a></td><td>
Returns the number of partitions on the disk.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_IDiskLayout_Partition">Partition</a></td><td>
Returns a specific partition by its index in the collection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Disk_IDiskLayout_PartitionStyle">PartitionStyle</a></td><td>
Returns the style of the disk or partition (MBR or GPT).</td></tr></table>&nbsp;
<a href="#idisklayout-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1.getenumerator#System_Collections_Generic_IEnumerable_1_GetEnumerator" target="_blank">GetEnumerator</a></td><td>
Returns an enumerator that iterates through the collection.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank">IEnumerable</a>(<a href="T_DataTools_Interop_Disk_IDiskPartition">IDiskPartition</a>).)</td></tr></table>&nbsp;
<a href="#idisklayout-interface">Back to Top</a>

## Remarks


## See Also


#### Reference
<a href="N_DataTools_Interop_Disk">DataTools.Interop.Disk Namespace</a><br />