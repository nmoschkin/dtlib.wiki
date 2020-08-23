# StructuredQuerySingleOption Enumeration
 

Provides a set of flags to be used with IQueryParser::SetOption and IQueryParser::GetOption to indicate individual options.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Native">DataTools.Interop.Native</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public enum StructuredQuerySingleOption
```

**VB**<br />
``` VB
Public Enumeration StructuredQuerySingleOption
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Interop.Native.StructuredQuerySingleOption.Schema">**Schema**</td><td>0</td><td>The value should be VT_LPWSTR and the path to a file containing a schema binary.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.StructuredQuerySingleOption.Locale">**Locale**</td><td>1</td><td>The value must be VT_EMPTY (the default) or a VT_UI4 that is an LCID. It is used as the locale of contents (not keywords) in the query to be searched for, when no other information is available. The default value is the current keyboard locale. Retrieving the value always returns a VT_UI4.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.StructuredQuerySingleOption.WordBreaker">**WordBreaker**</td><td>2</td><td>This option is used to override the default word breaker used when identifying keywords in queries. The default word breaker is chosen according to the language of the keywords (cf. SQSO_LANGUAGE_KEYWORDS below). When setting this option, the value should be VT_EMPTY for using the default word breaker, or a VT_UNKNOWN with an object supporting the IWordBreaker interface. Retrieving the option always returns a VT_UNKNOWN with an object supporting the IWordBreaker interface.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.StructuredQuerySingleOption.NaturalSyntax">**NaturalSyntax**</td><td>3</td><td>The value should be VT_EMPTY or VT_BOOL with VARIANT_TRUE to allow natural query syntax (the default) or VT_BOOL with VARIANT_FALSE to allow only advanced query syntax. Retrieving the option always returns a VT_BOOL. This option is now deprecated, use SQSO_SYNTAX.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.StructuredQuerySingleOption.AutomaticWildcard">**AutomaticWildcard**</td><td>4</td><td>The value should be VT_BOOL with VARIANT_TRUE to generate query expressions as if each word in the query had a star appended to it (unless followed by punctuation other than a parenthesis), or VT_EMPTY or VT_BOOL with VARIANT_FALSE to use the words as they are (the default). A word-wheeling application will generally want to set this option to true. Retrieving the option always returns a VT_BOOL.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.StructuredQuerySingleOption.TraceLevel">**TraceLevel**</td><td>5</td><td>Reserved. The value should be VT_EMPTY (the default) or VT_I4. Retrieving the option always returns a VT_I4.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.StructuredQuerySingleOption.LanguageKeywords">**LanguageKeywords**</td><td>6</td><td>The value must be a VT_UI4 that is a LANGID. It defaults to the default user UI language.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.StructuredQuerySingleOption.Syntax">**Syntax**</td><td>7</td><td>The value must be a VT_UI4 that is a STRUCTURED_QUERY_SYNTAX value. It defaults to SQS_NATURAL_QUERY_SYNTAX.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.StructuredQuerySingleOption.TimeZone">**TimeZone**</td><td>8</td><td>The value must be a VT_BLOB that is a copy of a TIME_ZONE_INFORMATION structure. It defaults to the current time zone.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.StructuredQuerySingleOption.ImplicitConnector">**ImplicitConnector**</td><td>9</td><td>This setting decides what connector should be assumed between conditions when none is specified. The value must be a VT_UI4 that is a CONDITION_TYPE. Only CT_AND_CONDITION and CT_OR_CONDITION are valid. It defaults to CT_AND_CONDITION.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.StructuredQuerySingleOption.ConnectorCase">**ConnectorCase**</td><td>10</td><td>This setting decides whether there are special requirements on the case of connector keywords (such as AND or OR). The value must be a VT_UI4 that is a CASE_REQUIREMENT value. It defaults to CASE_REQUIREMENT_UPPER_IF_AQS.</td></tr></table>

## See Also


#### Reference
<a href="N_DataTools_Interop_Native">DataTools.Interop.Native Namespace</a><br />