# VirtualDisk.Create Method 
 

Creates a new virtual disk device file.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Disk">DataTools.Interop.Disk</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static VirtualDisk Create(
	string imageFile,
	long diskSize,
	bool fixedSize,
	ref Guid id,
	ref Guid resiliencyId = null,
	int blockSize = 2097152,
	int sectorSize = 512,
	string sourcePath = null,
	VirtualStorageType sourceDiskType = VirtualStorageType.Unknown
)
```

**VB**<br />
``` VB
Public Shared Function Create ( 
	imageFile As String,
	diskSize As Long,
	fixedSize As Boolean,
	ByRef id As Guid,
	Optional ByRef resiliencyId As Guid = Nothing,
	Optional blockSize As Integer = 2097152,
	Optional sectorSize As Integer = 512,
	Optional sourcePath As String = Nothing,
	Optional sourceDiskType As VirtualStorageType = VirtualStorageType.Unknown
) As VirtualDisk
```


#### Parameters
&nbsp;<dl><dt>imageFile</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Full path to the destination image, including file extension (.vhd or .vhdx)</dd><dt>diskSize</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int64" target="_blank">System.Int64</a><br />The virtual size of the new disk.</dd><dt>fixedSize</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Indicates whether or not the size is fixed or virtual.</dd><dt>id</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.guid" target="_blank">System.Guid</a><br />Receives the Guid for the new drive.</dd><dt>resiliencyId (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.guid" target="_blank">System.Guid</a><br />The Resiliancy Guid.</dd><dt>blockSize (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />The transfer block size.</dd><dt>sectorSize (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />The virtual sector size.</dd><dt>sourcePath (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The cloning source (if any).</dd><dt>sourceDiskType (Optional)</dt><dd>Type: <a href="T_DataTools_Interop_Disk_VirtualStorageType">DataTools.Interop.Disk.VirtualStorageType</a><br />The cloning source disk type (if applicable).</dd></dl>

#### Return Value
Type: <a href="T_DataTools_Interop_Disk_VirtualDisk">VirtualDisk</a><br />A new VirtualDisk object.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Disk_VirtualDisk">VirtualDisk Class</a><br /><a href="N_DataTools_Interop_Disk">DataTools.Interop.Disk Namespace</a><br />