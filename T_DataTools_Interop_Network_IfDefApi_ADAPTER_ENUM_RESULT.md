# IfDefApi.ADAPTER_ENUM_RESULT Enumeration
 

\[Missing <summary> documentation for "T:DataTools.Interop.Network.IfDefApi.ADAPTER_ENUM_RESULT"\]

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Network">DataTools.Interop.Network</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public enum ADAPTER_ENUM_RESULT
```

**VB**<br />
``` VB
Public Enumeration ADAPTER_ENUM_RESULT
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Interop.Network.IfDefApi.ADAPTER_ENUM_RESULT.NO_ERROR">**NO_ERROR**</td><td>0</td><td>Success</td></tr><tr><td /><td target="F:DataTools.Interop.Network.IfDefApi.ADAPTER_ENUM_RESULT.ERROR_ADDRESS_NOT_ASSOCIATED">**ERROR_ADDRESS_NOT_ASSOCIATED**</td><td>1228</td><td>An address has not yet been associated with the network endpoint.DHCP lease information was available.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.IfDefApi.ADAPTER_ENUM_RESULT.ERROR_BUFFER_OVERFLOW">**ERROR_BUFFER_OVERFLOW**</td><td>111</td><td>The buffer size indicated by the SizePointer parameter is too small to hold the adapter information or the AdapterAddresses parameter is NULL.The SizePointer parameter returned points to the required size of the buffer to hold the adapter information.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.IfDefApi.ADAPTER_ENUM_RESULT.ERROR_INVALID_PARAMETER">**ERROR_INVALID_PARAMETER**</td><td>87</td><td>One of the parameters is invalid.This error is returned for any of the following conditions : the SizePointer parameter is NULL, the Address parameter is not AfInet, AfInet6, or AfUnspecified, or the address information for the parameters requested is greater than ULONG_MAX.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.IfDefApi.ADAPTER_ENUM_RESULT.ERROR_NOT_ENOUGH_MEMORY">**ERROR_NOT_ENOUGH_MEMORY**</td><td>8</td><td>Insufficient memory resources are available to complete the operation.</td></tr><tr><td /><td target="F:DataTools.Interop.Network.IfDefApi.ADAPTER_ENUM_RESULT.ERROR_NO_DATA">**ERROR_NO_DATA**</td><td>232</td><td>No addresses were found for the requested parameters.</td></tr></table>

## See Also


#### Reference
<a href="N_DataTools_Interop_Network">DataTools.Interop.Network Namespace</a><br />