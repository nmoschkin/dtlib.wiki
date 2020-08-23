# Utility.FileToSystem Method 
 

Converts a FILETIME structure into a DateTime object in the system time zone (generally UTC).

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Native">DataTools.Interop.Native</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static DateTime FileToSystem(
	PInvoke.FILETIME lpTime
)
```

**VB**<br />
``` VB
Public Shared Function FileToSystem ( 
	lpTime As PInvoke.FILETIME
) As DateTime
```


#### Parameters
&nbsp;<dl><dt>lpTime</dt><dd>Type: <a href="T_DataTools_Interop_Native_PInvoke_FILETIME">DataTools.Interop.Native.PInvoke.FILETIME</a><br />\[Missing <param name="lpTime"/> documentation for "M:DataTools.Interop.Native.Utility.FileToSystem(DataTools.Interop.Native.PInvoke.FILETIME)"\]</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.datetime" target="_blank">DateTime</a><br />

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Native_Utility">Utility Class</a><br /><a href="N_DataTools_Interop_Native">DataTools.Interop.Native Namespace</a><br />