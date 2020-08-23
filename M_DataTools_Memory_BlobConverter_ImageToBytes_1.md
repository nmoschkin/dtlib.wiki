# BlobConverter.ImageToBytes Method (Image, ImageFormat)
 

Converts the specified image into a byte array using the specified System.Drawing.Imaging.ImageFormat object.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public static byte[] ImageToBytes(
	Image operand,
	ImageFormat fmt
)
```

**VB**<br />
``` VB
Public Shared Function ImageToBytes ( 
	operand As Image,
	fmt As ImageFormat
) As Byte()
```


#### Parameters
&nbsp;<dl><dt>operand</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.drawing.image" target="_blank">System.Drawing.Image</a><br />The image to convert</dd><dt>fmt</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.drawing.imaging.imageformat" target="_blank">System.Drawing.Imaging.ImageFormat</a><br />The format object to use for conversion</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.byte" target="_blank">Byte</a>[]<br />A byte array representing the image in the specified format

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Memory_BlobConverter">BlobConverter Class</a><br /><a href="Overload_DataTools_Memory_BlobConverter_ImageToBytes">ImageToBytes Overload</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />