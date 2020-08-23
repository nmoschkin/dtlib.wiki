# QueryParserManagerOption Enumeration
 

Used by IQueryParserManager::SetOption to set parsing options. This can be used to specify schemas and localization options.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Native">DataTools.Interop.Native</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public enum QueryParserManagerOption
```

**VB**<br />
``` VB
Public Enumeration QueryParserManagerOption
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Interop.Native.QueryParserManagerOption.SchemaBinaryName">**SchemaBinaryName**</td><td>0</td><td>A VT_LPWSTR containing the name of the file that contains the schema binary. The default value is StructuredQuerySchema.bin for the SystemIndex catalog and StructuredQuerySchemaTrivial.bin for the trivial catalog.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.QueryParserManagerOption.PreLocalizedSchemaBinaryPath">**PreLocalizedSchemaBinaryPath**</td><td>1</td><td>Either a VT_BOOL or a VT_LPWSTR. If the value is a VT_BOOL and is FALSE, a pre-localized schema will not be used. If the value is a VT_BOOL and is TRUE, IQueryParserManager will use the pre-localized schema binary in "%ALLUSERSPROFILE%\Microsoft\Windows". If the value is a VT_LPWSTR, the value should contain the full path of the folder in which the pre-localized schema binary can be found. The default value is VT_BOOL with TRUE.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.QueryParserManagerOption.UnlocalizedSchemaBinaryPath">**UnlocalizedSchemaBinaryPath**</td><td>2</td><td>A VT_LPWSTR containing the full path to the folder that contains the unlocalized schema binary. The default value is "%SYSTEMROOT%\System32".</td></tr><tr><td /><td target="F:DataTools.Interop.Native.QueryParserManagerOption.LocalizedSchemaBinaryPath">**LocalizedSchemaBinaryPath**</td><td>3</td><td>A VT_LPWSTR containing the full path to the folder that contains the localized schema binary that can be read and written to as needed. The default value is "%LOCALAPPDATA%\Microsoft\Windows".</td></tr><tr><td /><td target="F:DataTools.Interop.Native.QueryParserManagerOption.AppendLCIDToLocalizedPath">**AppendLCIDToLocalizedPath**</td><td>4</td><td>A VT_BOOL. If TRUE, then the paths for pre-localized and localized binaries have "\(LCID)" appended to them, where language code identifier (LCID) is the decimal locale ID for the localized language. The default is TRUE.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.QueryParserManagerOption.LocalizerSupport">**LocalizerSupport**</td><td>5</td><td>A VT_UNKNOWN with an object supporting ISchemaLocalizerSupport. This object will be used instead of the default localizer support object.</td></tr></table>

## See Also


#### Reference
<a href="N_DataTools_Interop_Native">DataTools.Interop.Native Namespace</a><br />