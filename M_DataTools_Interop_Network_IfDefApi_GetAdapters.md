# IfDefApi.GetAdapters Method 
 

Retrieves a linked, unmanaged structure array of IP_ADAPTER_ADDRESSES, enumerating all network interfaces on the system. This function is internal to the managed API in this assembly and is not intended to be used independently from it. The results of this function are abstracted into the managed <a href="T_DataTools_Interop_Network_AdapterWrap_AdaptersCollection">AdapterWrap.AdaptersCollection</a> class. Use that, instead.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Network">DataTools.Interop.Network</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static IfDefApi.IP_ADAPTER_ADDRESSES[] GetAdapters(
	ref MemPtr origPtr = null,
	bool noRelease = true
)
```

**VB**<br />
``` VB
Public Shared Function GetAdapters ( 
	Optional ByRef origPtr As MemPtr = Nothing,
	Optional noRelease As Boolean = true
) As IfDefApi.IP_ADAPTER_ADDRESSES()
```


#### Parameters
&nbsp;<dl><dt>origPtr (Optional)</dt><dd>Type: <a href="T_DataTools_Memory_MemPtr">DataTools.Memory.MemPtr</a><br />Receives the memory pointer for the memory allocated to retrieve the information from the system.</dd><dt>noRelease (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Specifies that the memory will not be released after usage (this is a typical scenario).</dd></dl>

#### Return Value
Type: <a href="T_DataTools_Interop_Network_IfDefApi_IP_ADAPTER_ADDRESSES">IfDefApi.IP_ADAPTER_ADDRESSES</a>[]<br />A linked, unmanaged structure array of IP_ADAPTER_ADDRESSES.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Network_IfDefApi">IfDefApi Class</a><br /><a href="N_DataTools_Interop_Network">DataTools.Interop.Network Namespace</a><br />