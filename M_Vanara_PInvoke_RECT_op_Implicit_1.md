# RECT&nbsp;Implicit Conversion (RECT to Rectangle)
 

Performs an implicit conversion from <a href="T_Vanara_PInvoke_RECT">RECT</a> to <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">Rectangle</a>.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static implicit operator Rectangle (
	RECT r
)
```

**VB**<br />
``` VB
Public Shared Widening Operator CType ( 
	r As RECT
) As Rectangle
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinDef/RECT.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>r</dt><dd>Type: <a href="T_Vanara_PInvoke_RECT">Vanara.PInvoke.RECT</a><br />The <a href="T_Vanara_PInvoke_RECT">RECT</a> structure.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">Rectangle</a><br />The result of the conversion.

## See Also


#### Reference
<a href="T_Vanara_PInvoke_RECT">RECT Structure</a><br /><a href="Overload_Vanara_PInvoke_RECT_op_Implicit">Implicit Overload</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />