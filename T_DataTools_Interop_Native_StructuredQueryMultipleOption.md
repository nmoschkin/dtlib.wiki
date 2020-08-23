# StructuredQueryMultipleOption Enumeration
 

Provides a set of flags to be used with IQueryParser::SetMultiOption to indicate individual options.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Native">DataTools.Interop.Native</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public enum StructuredQueryMultipleOption
```

**VB**<br />
``` VB
Public Enumeration StructuredQueryMultipleOption
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Interop.Native.StructuredQueryMultipleOption.VirtualProperty">**VirtualProperty**</td><td>0</td><td>The key should be property name P. The value should be a VT_UNKNOWN with an IEnumVARIANT which has two values: a VT_BSTR that is another property name Q and a VT_I4 that is a CONDITION_OPERATION cop. A predicate with property name P, some operation and a value V will then be replaced by a predicate with property name Q, operation cop and value V before further processing happens.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.StructuredQueryMultipleOption.DefaultProperty">**DefaultProperty**</td><td>1</td><td>The key should be a value type name V. The value should be a VT_LPWSTR with a property name P. A predicate with no property name and a value of type V (or any subtype of V) will then use property P.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.StructuredQueryMultipleOption.GeneratorForType">**GeneratorForType**</td><td>2</td><td>The key should be a value type name V. The value should be a VT_UNKNOWN with a IConditionGenerator G. The GenerateForLeaf method of G will then be applied to any predicate with value type V and if it returns a query expression, that will be used. If it returns NULL, normal processing will be used instead.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.StructuredQueryMultipleOption.MapProperty">**MapProperty**</td><td>3</td><td>The key should be a property name P. The value should be a VT_VECTOR|VT_LPWSTR, where each string is a property name. The count must be at least one. This "map" will be added to those of the loaded schema and used during resolution. A second call with the same key will replace the current map. If the value is VT_NULL, the map will be removed.</td></tr></table>

## See Also


#### Reference
<a href="N_DataTools_Interop_Native">DataTools.Interop.Native Namespace</a><br />