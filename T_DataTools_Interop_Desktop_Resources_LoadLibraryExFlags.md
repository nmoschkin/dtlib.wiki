# Resources.LoadLibraryExFlags Enumeration
 

Flags to be used with LoadLibraryEx

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum LoadLibraryExFlags
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration LoadLibraryExFlags
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Interop.Desktop.Resources.LoadLibraryExFlags.DONT_RESOLVE_DLL_REFERENCES">**DONT_RESOLVE_DLL_REFERENCES**</td><td>1</td><td>If this value is used, and the executable module is a DLL, the system does not call DllMain for process and thread initialization and termination. Also, the system does not load additional executable modules that are referenced by the specified module.</td></tr><tr><td /><td target="F:DataTools.Interop.Desktop.Resources.LoadLibraryExFlags.LOAD_IGNORE_CODE_AUTHZ_LEVEL">**LOAD_IGNORE_CODE_AUTHZ_LEVEL**</td><td>16</td><td>If this value is used, the system does not check OnlineAppLocker rules or apply OnlineSoftware Restriction Policies for the DLL. This action applies only to the DLL being loaded and not to its dependencies. This value is recommended for use in setup programs that must run extracted DLLs during installation.</td></tr><tr><td /><td target="F:DataTools.Interop.Desktop.Resources.LoadLibraryExFlags.LOAD_LIBRARY_AS_DATAFILE">**LOAD_LIBRARY_AS_DATAFILE**</td><td>2</td><td>If this value is used, the system maps the file into the calling process's virtual address space as if it were a data file. Nothing is done to execute or prepare to execute the mapped file. Therefore, you cannot call functions like GetModuleFileName, GetModuleHandle or GetProcAddress with this DLL. Using this value causes writes to read-only memory to raise an access violation. Use this flag when you want to load a DLL only to extract messages or resources from it.</td></tr><tr><td /><td target="F:DataTools.Interop.Desktop.Resources.LoadLibraryExFlags.LOAD_LIBRARY_AS_DATAFILE_EXCLUSIVE">**LOAD_LIBRARY_AS_DATAFILE_EXCLUSIVE**</td><td>64</td><td>Similar to LOAD_LIBRARY_AS_DATAFILE, except that the DLL file is opened with exclusive write access for the calling process. Other processes cannot open the DLL file for write access while it is in use. However, the DLL can still be opened by other processes.</td></tr><tr><td /><td target="F:DataTools.Interop.Desktop.Resources.LoadLibraryExFlags.LOAD_LIBRARY_AS_IMAGE_RESOURCE">**LOAD_LIBRARY_AS_IMAGE_RESOURCE**</td><td>32</td><td>If this value is used, the system maps the file into the process's virtual address space as an image file. However, the loader does not load the static imports or perform the other usual initialization steps. Use this flag when you want to load a DLL only to extract messages or resources from it. If forced integrity checking is desired for the loaded file then LOAD_LIBRARY_AS_IMAGE is recommended instead.</td></tr><tr><td /><td target="F:DataTools.Interop.Desktop.Resources.LoadLibraryExFlags.LOAD_LIBRARY_SEARCH_APPLICATION_DIR">**LOAD_LIBRARY_SEARCH_APPLICATION_DIR**</td><td>512</td><td>If this value is used, the application's installation directory is searched for the DLL and its dependencies. Directories in the standard search path are not searched. This value cannot be combined with LOAD_WITH_ALTERED_SEARCH_PATH.</td></tr><tr><td /><td target="F:DataTools.Interop.Desktop.Resources.LoadLibraryExFlags.LOAD_LIBRARY_SEARCH_DEFAULT_DIRS">**LOAD_LIBRARY_SEARCH_DEFAULT_DIRS**</td><td>4096</td><td>This value is a combination of LOAD_LIBRARY_SEARCH_APPLICATION_DIR, LOAD_LIBRARY_SEARCH_SYSTEM32, and LOAD_LIBRARY_SEARCH_USER_DIRS. Directories in the standard search path are not searched. This value cannot be combined with LOAD_WITH_ALTERED_SEARCH_PATH.</td></tr><tr><td /><td target="F:DataTools.Interop.Desktop.Resources.LoadLibraryExFlags.LOAD_LIBRARY_SEARCH_DLL_LOAD_DIR">**LOAD_LIBRARY_SEARCH_DLL_LOAD_DIR**</td><td>256</td><td>If this value is used, the directory that contains the DLL is temporarily added to the beginning of the list of directories that are searched for the DLL's dependencies. Directories in the standard search path are not searched.</td></tr><tr><td /><td target="F:DataTools.Interop.Desktop.Resources.LoadLibraryExFlags.LOAD_LIBRARY_SEARCH_SYSTEM32">**LOAD_LIBRARY_SEARCH_SYSTEM32**</td><td>2048</td><td>If this value is used, %windows%\system32 is searched for the DLL and its dependencies. Directories in the standard search path are not searched. This value cannot be combined with LOAD_WITH_ALTERED_SEARCH_PATH.</td></tr><tr><td /><td target="F:DataTools.Interop.Desktop.Resources.LoadLibraryExFlags.LOAD_LIBRARY_SEARCH_USER_DIRS">**LOAD_LIBRARY_SEARCH_USER_DIRS**</td><td>1024</td><td>If this value is used, directories added using the AddDllDirectory or the SetDllDirectory function are searched for the DLL and its dependencies. If more than one directory has been added, the order in which the directories are searched is unspecified. Directories in the standard search path are not searched. This value cannot be combined with LOAD_WITH_ALTERED_SEARCH_PATH.</td></tr><tr><td /><td target="F:DataTools.Interop.Desktop.Resources.LoadLibraryExFlags.LOAD_WITH_ALTERED_SEARCH_PATH">**LOAD_WITH_ALTERED_SEARCH_PATH**</td><td>8</td><td>If this value is used and lpFileName specifies an absolute path, the system uses the alternate file search strategy discussed in the Remarks section to find associated executable modules that the specified module causes to be loaded. If this value is used and lpFileName specifies a relative path, the behavior is undefined.</td></tr></table>

## Remarks


## See Also


#### Reference
<a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop Namespace</a><br />