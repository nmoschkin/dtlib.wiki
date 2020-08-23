# HidFeatures.OpenHid Method 
 

Opens a HID device for access.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Usb">DataTools.Interop.Usb</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static IntPtr OpenHid(
	HidDeviceInfo device
)
```

**VB**<br />
``` VB
Public Shared Function OpenHid ( 
	device As HidDeviceInfo
) As IntPtr
```


#### Parameters
&nbsp;<dl><dt>device</dt><dd>Type: <a href="T_DataTools_Interop_Usb_HidDeviceInfo">DataTools.Interop.Usb.HidDeviceInfo</a><br />The HidDeviceInfo object of the device.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">IntPtr</a><br />A handle to the open device (close with CloseHid).

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Usb_HidFeatures">HidFeatures Class</a><br /><a href="N_DataTools_Interop_Usb">DataTools.Interop.Usb Namespace</a><br />