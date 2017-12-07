# SafeHGlobalHandle Constructor (String)
 

Allocates from unmanaged memory to represent a Unicode string (WSTR) and marshal this to a native PWSTR.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public SafeHGlobalHandle(
	string s
)
```

**VB**<br />
``` VB
Public Sub New ( 
	s As String
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/SafeHGlobalHandle.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>s</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The string value.</dd></dl>

#### Return Value
Type: <br />SafeHGlobalHandle object to an native (unmanaged) Unicode string

## See Also


#### Reference
<a href="T_Vanara_InteropServices_SafeHGlobalHandle">SafeHGlobalHandle Class</a><br /><a href="Overload_Vanara_InteropServices_SafeHGlobalHandle__ctor">SafeHGlobalHandle Overload</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />