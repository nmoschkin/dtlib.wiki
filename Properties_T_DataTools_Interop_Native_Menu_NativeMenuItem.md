# NativeMenuItem Properties
 

The <a href="T_DataTools_Interop_Native_Menu_NativeMenuItem">NativeMenuItem</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Native_Menu_NativeMenuItem_Bitmap">Bitmap</a></td><td>
Dynamically get or set the bitmap for the item.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Native_Menu_NativeMenuItem_Data">Data</a></td><td>
Gets or sets the item data, in bytes. It is assumed that the data in question will have a size descriptor preamble in memory of type Integer (32 bit signed ordinal). The preamble is not returned, and a size-containing preamble should not be set when the value is set to a byte array.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Native_Menu_NativeMenuItem_hBitmap">hBitmap</a></td><td>
Set the.DangerousGetHandle to the item bitmap, directly, without a GDI+ Bitmap object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DataTools_Interop_Native_Menu_NativeMenuItem_Icon">Icon</a></td><td>
Convert an icon into a bitmap and set it into the menu.</td></tr></table>&nbsp;
<a href="#nativemenuitem-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_DataTools_Interop_Native_Menu_NativeMenuItem">NativeMenuItem Class</a><br /><a href="N_DataTools_Interop_Native_Menu">DataTools.Interop.Native.Menu Namespace</a><br />