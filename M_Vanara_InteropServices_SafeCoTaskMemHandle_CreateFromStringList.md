# SafeCoTaskMemHandle.CreateFromStringList Method 
 

Allocates from unmanaged memory sufficient memory to hold an array of strings.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static SafeCoTaskMemHandle CreateFromStringList(
	IEnumerable<string> values,
	StringListPackMethod packing = StringListPackMethod.Concatenated,
	CharSet charSet = CharSet.Auto,
	int prefixBytes = 0
)
```

**VB**<br />
``` VB
Public Shared Function CreateFromStringList ( 
	values As IEnumerable(Of String),
	Optional packing As StringListPackMethod = StringListPackMethod.Concatenated,
	Optional charSet As CharSet = CharSet.Auto,
	Optional prefixBytes As Integer = 0
) As SafeCoTaskMemHandle
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/SafeCoTaskMemHandle.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>values</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />The list of strings.</dd><dt>packing (Optional)</dt><dd>Type: <a href="T_Vanara_InteropServices_StringListPackMethod">Vanara.InteropServices.StringListPackMethod</a><br />The packing type for the strings.</dd><dt>charSet (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/aw448d0k" target="_blank">System.Runtime.InteropServices.CharSet</a><br />The character set to use for the strings.</dd><dt>prefixBytes (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of bytes preceding the trailing strings.</dd></dl>

#### Return Value
Type: <a href="T_Vanara_InteropServices_SafeCoTaskMemHandle">SafeCoTaskMemHandle</a><br /><a href="T_Vanara_InteropServices_SafeCoTaskMemHandle">SafeCoTaskMemHandle</a> object to an native (unmanaged) array of strings stored using the *packing* model and the character set defined by *charSet*.

## See Also


#### Reference
<a href="T_Vanara_InteropServices_SafeCoTaskMemHandle">SafeCoTaskMemHandle Class</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />