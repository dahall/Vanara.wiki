# SafeCoTaskMemHandle&nbsp;Implicit Conversion (IntPtr to SafeCoTaskMemHandle)
 

Converts an <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> to a <a href="T_Vanara_InteropServices_SafeCoTaskMemHandle">SafeCoTaskMemHandle</a> where it owns the reference.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static implicit operator SafeCoTaskMemHandle (
	IntPtr ptr
)
```

**VB**<br />
``` VB
Public Shared Widening Operator CType ( 
	ptr As IntPtr
) As SafeCoTaskMemHandle
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/SafeCoTaskMemHandle.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>ptr</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>.</dd></dl>

#### Return Value
Type: <a href="T_Vanara_InteropServices_SafeCoTaskMemHandle">SafeCoTaskMemHandle</a><br />The result of the conversion.

## See Also


#### Reference
<a href="T_Vanara_InteropServices_SafeCoTaskMemHandle">SafeCoTaskMemHandle Class</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />