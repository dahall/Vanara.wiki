# SafeMemoryHandle(*TMem*)&nbsp;Explicit Conversion (SafeMemoryHandle(*TMem*) to IntPtr)
 

Returns the <a href="T_Vanara_InteropServices_SafeMemoryHandle_1">SafeMemoryHandle(TMem)</a> as an <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>. This is a dangerous call as the value is mutable.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public static explicit operator IntPtr (
	SafeMemoryHandle<TMem> h
)
```

**VB**<br />
``` VB
Public Shared Narrowing Operator CType ( 
	h As SafeMemoryHandle(Of TMem)
) As IntPtr
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/SafeMemoryHandle.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>h</dt><dd>Type: <a href="T_Vanara_InteropServices_SafeMemoryHandle_1">Vanara.InteropServices.SafeMemoryHandle</a>(<a href="T_Vanara_InteropServices_SafeMemoryHandle_1">*TMem*</a>)<br />The <a href="T_Vanara_InteropServices_SafeMemoryHandle_1">SafeMemoryHandle(TMem)</a> instance.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a><br />The result of the conversion.

## See Also


#### Reference
<a href="T_Vanara_InteropServices_SafeMemoryHandle_1">SafeMemoryHandle(TMem) Class</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />