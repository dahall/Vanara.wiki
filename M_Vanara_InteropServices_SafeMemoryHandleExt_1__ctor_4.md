# SafeMemoryHandleExt(*TMem*) Constructor (String, CharSet)
 

Allocates from unmanaged memory to represent a Unicode string (WSTR) and marshal this to a native PWSTR.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
protected SafeMemoryHandleExt(
	string s,
	CharSet charSet = CharSet.Unicode
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	s As String,
	Optional charSet As CharSet = CharSet.Unicode
)
```


#### Parameters
&nbsp;<dl><dt>s</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The string value.</dd><dt>charSet (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/aw448d0k" target="_blank">System.Runtime.InteropServices.CharSet</a><br />The character set of the string.</dd></dl>

#### Return Value
Type: <br />SafeMemoryHandleExt object to an native (unmanaged) string

## See Also


#### Reference
<a href="T_Vanara_InteropServices_SafeMemoryHandleExt_1">SafeMemoryHandleExt(TMem) Class</a><br /><a href="Overload_Vanara_InteropServices_SafeMemoryHandleExt_1__ctor">SafeMemoryHandleExt(TMem) Overload</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />