# GenericSafeHandle&nbsp;Implicit Conversion (GenericSafeHandle to IntPtr)
 

Performs an implicit conversion from <a href="T_Vanara_InteropServices_GenericSafeHandle">GenericSafeHandle</a> to <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public static implicit operator IntPtr (
	GenericSafeHandle h
)
```

**VB**<br />
``` VB
Public Shared Widening Operator CType ( 
	h As GenericSafeHandle
) As IntPtr
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/GenericSafeHandle.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>h</dt><dd>Type: <a href="T_Vanara_InteropServices_GenericSafeHandle">Vanara.InteropServices.GenericSafeHandle</a><br />The <a href="T_Vanara_InteropServices_GenericSafeHandle">GenericSafeHandle</a> instance.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a><br />The value of the handle. Use caution when using this value as it can be closed by the disposal of the parent <a href="T_Vanara_InteropServices_GenericSafeHandle">GenericSafeHandle</a>.

## See Also


#### Reference
<a href="T_Vanara_InteropServices_GenericSafeHandle">GenericSafeHandle Class</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />