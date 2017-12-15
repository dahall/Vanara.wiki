# SafeCoTaskMemString&nbsp;Implicit Conversion (SafeCoTaskMemString to String)
 

Returns the string value held by a <a href="T_Vanara_InteropServices_SafeCoTaskMemString">SafeCoTaskMemString</a>.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static implicit operator string (
	SafeCoTaskMemString s
)
```

**VB**<br />
``` VB
Public Shared Widening Operator CType ( 
	s As SafeCoTaskMemString
) As String
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/SafeCoTaskMemString.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>s</dt><dd>Type: <a href="T_Vanara_InteropServices_SafeCoTaskMemString">Vanara.InteropServices.SafeCoTaskMemString</a><br />The <a href="T_Vanara_InteropServices_SafeCoTaskMemString">SafeCoTaskMemString</a> instance.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> value held by the <a href="T_Vanara_InteropServices_SafeCoTaskMemString">SafeCoTaskMemString</a> or `null` if the handle or value is invalid.

## See Also


#### Reference
<a href="T_Vanara_InteropServices_SafeCoTaskMemString">SafeCoTaskMemString Class</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />