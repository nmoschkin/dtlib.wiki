# DevEnumPublic.EnumerateDevices(*T*) Method 
 

Enumerate devices of DeviceInfo T with the specified hardware class Id.

**Namespace:**&nbsp;<a href="N_DataTools_Interop">DataTools.Interop</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static T[] EnumerateDevices<T>(
	Guid ClassId,
	ClassDevFlags flags = ClassDevFlags.Present|ClassDevFlags.DeviceInterface
)
where T : new(), DeviceInfo

```

**VB**<br />
``` VB
Public Shared Function EnumerateDevices(Of T As {New, DeviceInfo}) ( 
	ClassId As Guid,
	Optional flags As ClassDevFlags = ClassDevFlags.Present Or ClassDevFlags.DeviceInterface
) As T()
```


#### Parameters
&nbsp;<dl><dt>ClassId</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.guid" target="_blank">System.Guid</a><br />A system GUID_DEVINTERFACE or GUID_DEVCLASS value.</dd><dt>flags (Optional)</dt><dd>Type: <a href="T_DataTools_Interop_Native_ClassDevFlags">DataTools.Interop.Native.ClassDevFlags</a><br />Optional flags to pass to the enumerator.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>A DeviceInfo-based object.</dd></dl>

#### Return Value
Type: *T*[]<br />An array of T

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_DevEnumPublic">DevEnumPublic Class</a><br /><a href="N_DataTools_Interop">DataTools.Interop Namespace</a><br />