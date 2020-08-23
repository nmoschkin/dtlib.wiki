# MemoryProtectionFlags Enumeration
 

\[Missing <summary> documentation for "T:DataTools.Memory.Internal.MemoryProtectionFlags"\]

**Namespace:**&nbsp;<a href="N_DataTools_Memory_Internal">DataTools.Memory.Internal</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum MemoryProtectionFlags
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration MemoryProtectionFlags
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Memory.Internal.MemoryProtectionFlags.PAGE_EXECUTE">**PAGE_EXECUTE**</td><td>16</td><td>Enables execute access to the committed region of pages. An attempt to read from or write to the committed region results in an access violation.</td></tr><tr><td /><td target="F:DataTools.Memory.Internal.MemoryProtectionFlags.PAGE_EXECUTE_READ">**PAGE_EXECUTE_READ**</td><td>32</td><td>Enables execute or read-only access to the committed region of pages. An attempt to write to the committed region results in an access violation.</td></tr><tr><td /><td target="F:DataTools.Memory.Internal.MemoryProtectionFlags.PAGE_EXECUTE_READWRITE">**PAGE_EXECUTE_READWRITE**</td><td>64</td><td>Enables execute, read-only, or read/write access to the committed region of pages.</td></tr><tr><td /><td target="F:DataTools.Memory.Internal.MemoryProtectionFlags.PAGE_EXECUTE_WRITECOPY">**PAGE_EXECUTE_WRITECOPY**</td><td>128</td><td>Enables execute, read-only, or copy-on-write access to a mapped view of a file mapping object. An attempt to write to a committed copy-on-write page results in a private copy of the page being made for the process. The private page is marked as PAGE_EXECUTE_READWRITE, and the change is written to the new page.</td></tr><tr><td /><td target="F:DataTools.Memory.Internal.MemoryProtectionFlags.PAGE_NOACCESS">**PAGE_NOACCESS**</td><td>1</td><td>Disables all access to the committed region of pages. An attempt to read from, write to, or execute the committed region results in an access violation.</td></tr><tr><td /><td target="F:DataTools.Memory.Internal.MemoryProtectionFlags.PAGE_READONLY">**PAGE_READONLY**</td><td>2</td><td>Enables read-only access to the committed region of pages. An attempt to write to the committed region results in an access violation. If Data Execution Prevention is enabled, an attempt to execute code in the committed region results in an access violation.</td></tr><tr><td /><td target="F:DataTools.Memory.Internal.MemoryProtectionFlags.PAGE_READWRITE">**PAGE_READWRITE**</td><td>4</td><td>Enables read-only or read/write access to the committed region of pages. If Data Execution Prevention is enabled, attempting to execute code in the committed region results in an access violation.</td></tr><tr><td /><td target="F:DataTools.Memory.Internal.MemoryProtectionFlags.PAGE_WRITECOPY">**PAGE_WRITECOPY**</td><td>8</td><td>Enables read-only or copy-on-write access to a mapped view of a file mapping object. An attempt to write to a committed copy-on-write page results in a private copy of the page being made for the process. The private page is marked as PAGE_READWRITE, and the change is written to the new page. If Data Execution Prevention is enabled, attempting to execute code in the committed region results in an access violation.</td></tr><tr><td /><td target="F:DataTools.Memory.Internal.MemoryProtectionFlags.PAGE_GUARD">**PAGE_GUARD**</td><td>256</td><td>Pages in the region become guard pages. Any attempt to access a guard page causes the system to raise a STATUS_GUARD_PAGE_VIOLATION exception and turn off the guard page status. Guard pages thus act as a one-time access alarm. For more information, see Creating Guard Pages.</td></tr><tr><td /><td target="F:DataTools.Memory.Internal.MemoryProtectionFlags.PAGE_NOCACHE">**PAGE_NOCACHE**</td><td>512</td><td>Sets all pages to be non-cachable. Applications should not use this attribute except when explicitly required for a device. Using the interlocked functions with memory that is mapped with SEC_NOCACHE can result in an EXCEPTION_ILLEGAL_INSTRUCTION exception.</td></tr><tr><td /><td target="F:DataTools.Memory.Internal.MemoryProtectionFlags.PAGE_WRITECOMBINE">**PAGE_WRITECOMBINE**</td><td>1024</td><td>Sets all pages to be write-combined.</td></tr></table>

## See Also


#### Reference
<a href="N_DataTools_Memory_Internal">DataTools.Memory.Internal Namespace</a><br />