# HidDeviceInfo.HidGetFeature Method (Byte, Byte[], Int32)
 

Returns the raw byte data for a Hid feature code.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Usb">DataTools.Interop.Usb</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public bool HidGetFeature(
	byte featureCode,
	ref byte[] result,
	int expectedSize
)
```

**VB**<br />
``` VB
Public Function HidGetFeature ( 
	featureCode As Byte,
	ByRef result As Byte(),
	expectedSize As Integer
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>featureCode</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.byte" target="_blank">System.Byte</a><br />The Hid feature code to retrieve.</dd><dt>result</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.byte" target="_blank">System.Byte</a>[]<br />Receives the result of the operation.</dd><dt>expectedSize</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />The expected size, in bytes, of the result.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">Boolean</a><br />True if successful.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Usb_HidDeviceInfo">HidDeviceInfo Class</a><br /><a href="Overload_DataTools_Interop_Usb_HidDeviceInfo_HidGetFeature">HidGetFeature Overload</a><br /><a href="N_DataTools_Interop_Usb">DataTools.Interop.Usb Namespace</a><br />