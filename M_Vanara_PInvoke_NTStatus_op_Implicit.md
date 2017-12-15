# NTStatus&nbsp;Implicit Conversion (UInt32 to NTStatus)
 

Performs an implicit conversion from <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a> to <a href="T_Vanara_PInvoke_NTStatus">NTStatus</a>.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static implicit operator NTStatus (
	uint value
)
```

**VB**<br />
``` VB
Public Shared Widening Operator CType ( 
	value As UInteger
) As NTStatus
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinError/NTStatus.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The value.</dd></dl>

#### Return Value
Type: <a href="T_Vanara_PInvoke_NTStatus">NTStatus</a><br />The result of the conversion.

## See Also


#### Reference
<a href="T_Vanara_PInvoke_NTStatus">NTStatus Structure</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />