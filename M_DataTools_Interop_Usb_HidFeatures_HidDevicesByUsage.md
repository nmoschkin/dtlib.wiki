# HidFeatures.HidDevicesByUsage Method 
 

Enumerates all HID devices in a specific HID class.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Usb">DataTools.Interop.Usb</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static HidDeviceInfo[] HidDevicesByUsage(
	HidUsagePage u
)
```

**VB**<br />
``` VB
Public Shared Function HidDevicesByUsage ( 
	u As HidUsagePage
) As HidDeviceInfo()
```


#### Parameters
&nbsp;<dl><dt>u</dt><dd>Type: <a href="T_DataTools_Interop_Usb_HidUsagePage">DataTools.Interop.Usb.HidUsagePage</a><br />The HID usage page type devices to return.</dd></dl>

#### Return Value
Type: <a href="T_DataTools_Interop_Usb_HidDeviceInfo">HidDeviceInfo</a>[]<br />An array of HidDeviceInfo objects.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Usb_HidFeatures">HidFeatures Class</a><br /><a href="N_DataTools_Interop_Usb">DataTools.Interop.Usb Namespace</a><br />