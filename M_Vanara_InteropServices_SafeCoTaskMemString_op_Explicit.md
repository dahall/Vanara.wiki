# SafeCoTaskMemString&nbsp;Explicit Conversion (SafeCoTaskMemString to IntPtr)
 

Returns the value of the <a href="http://msdn2.microsoft.com/en-us/library/exzskf0s" target="_blank">handle</a> field.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static explicit operator IntPtr (
	SafeCoTaskMemString s
)
```

**VB**<br />
``` VB
Public Shared Narrowing Operator CType ( 
	s As SafeCoTaskMemString
) As IntPtr
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/SafeCoTaskMemString.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>s</dt><dd>Type: <a href="T_Vanara_InteropServices_SafeCoTaskMemString">Vanara.InteropServices.SafeCoTaskMemString</a><br />The <a href="T_Vanara_InteropServices_SafeCoTaskMemString">SafeCoTaskMemString</a> instance.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a><br />An <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> representing the value of the handle field. If the handle has been marked invalid with <a href="http://msdn2.microsoft.com/en-us/library/18fth6d8" target="_blank">SetHandleAsInvalid()</a>, this method still returns the original handle value, which can be a stale value.

## See Also


#### Reference
<a href="T_Vanara_InteropServices_SafeCoTaskMemString">SafeCoTaskMemString Class</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />