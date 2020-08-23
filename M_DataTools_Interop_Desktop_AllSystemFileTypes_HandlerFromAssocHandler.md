# AllSystemFileTypes.HandlerFromAssocHandler Method 
 

Retrieves a UIHandler object base on the IAssocHandler from a cache or creates and returns a new one if it does not already exist.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public UIHandler HandlerFromAssocHandler(
	IAssocHandler assoc,
	string ext
)
```

**VB**<br />
``` VB
Public Function HandlerFromAssocHandler ( 
	assoc As IAssocHandler,
	ext As String
) As UIHandler
```


#### Parameters
&nbsp;<dl><dt>assoc</dt><dd>Type: IAssocHandler<br />The IAssocHandler from which to build the new object.</dd><dt>ext</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The Extension of the file type the IAssocHandler handles.</dd></dl>

#### Return Value
Type: <a href="T_DataTools_Interop_Desktop_UIHandler">UIHandler</a><br />A new UIHandler object

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Desktop_AllSystemFileTypes">AllSystemFileTypes Class</a><br /><a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop Namespace</a><br />