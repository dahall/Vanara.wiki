# NTStatus&nbsp;Explicit Conversion (NTStatus to UInt32)
 

Performs an explicit conversion from <a href="T_Vanara_PInvoke_NTStatus">NTStatus</a> to <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static explicit operator uint (
	NTStatus value
)
```

**VB**<br />
``` VB
Public Shared Narrowing Operator CType ( 
	value As NTStatus
) As UInteger
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinError/NTStatus.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="T_Vanara_PInvoke_NTStatus">Vanara.PInvoke.NTStatus</a><br />The value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a><br />The result of the conversion.

## See Also


#### Reference
<a href="T_Vanara_PInvoke_NTStatus">NTStatus Structure</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />