# IMemoryHeap(*T*) Interface
 

\[Missing <summary> documentation for "T:DataTools.Memory.IMemoryHeap`1"\]

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public interface IMemoryHeap<T>
where T : IDisposable

```

**VB**<br />
``` VB
Public Interface IMemoryHeap(Of T As IDisposable)
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "T:DataTools.Memory.IMemoryHeap`1"\]</dd></dl>&nbsp;
The IMemoryHeap(T) type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_IMemoryHeap_1_HasMaxSize">HasMaxSize</a></td><td>
Returns true if this heap has a maximum size.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_IMemoryHeap_1_InitialSize">InitialSize</a></td><td>
Returns the initial size of the heap.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_IMemoryHeap_1_IsDestroyed">IsDestroyed</a></td><td>
Gets a value indicating whether the heap has been destroyed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Memory_IMemoryHeap_1_MaxSize">MaxSize</a></td><td>
Returns the maximum size of the heap.</td></tr></table>&nbsp;
<a href="#imemoryheap(*t*)-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_IMemoryHeap_1_CreateItem">CreateItem</a></td><td>
Create a new memory object from this heap.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_IMemoryHeap_1_DangerousGetHandle">DangerousGetHandle</a></td><td>
Returns the underlying pointer of this heap.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_IMemoryHeap_1_DestroyHeap">DestroyHeap</a></td><td>
Destroys the buffer and all of its contents.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_IMemoryHeap_1_DestroyItem">DestroyItem</a></td><td>
Destroys the allocation associated with the object, and calls its Dispose method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DataTools_Memory_IMemoryHeap_1_GetItems">GetItems</a></td><td>
Returns an array of objects created from this heap</td></tr></table>&nbsp;
<a href="#imemoryheap(*t*)-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />