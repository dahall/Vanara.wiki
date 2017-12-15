# SafeCoTaskMemString Constructor (Int32, CharSet)
 

Initializes a new instance of the <a href="T_Vanara_InteropServices_SafeCoTaskMemString">SafeCoTaskMemString</a> class.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public SafeCoTaskMemString(
	int charLen,
	CharSet charSet = CharSet.Unicode
)
```

**VB**<br />
``` VB
Public Sub New ( 
	charLen As Integer,
	Optional charSet As CharSet = CharSet.Unicode
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/SafeCoTaskMemString.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>charLen</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The size of the buffer in characters, including the null character terminator.</dd><dt>charSet (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/aw448d0k" target="_blank">System.Runtime.InteropServices.CharSet</a><br />The character set.</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_InteropServices_SafeCoTaskMemString">SafeCoTaskMemString Class</a><br /><a href="Overload_Vanara_InteropServices_SafeCoTaskMemString__ctor">SafeCoTaskMemString Overload</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />