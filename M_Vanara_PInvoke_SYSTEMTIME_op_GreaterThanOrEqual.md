# SYSTEMTIME.GreaterThanOrEqual Operator 
 

Determines whether one specified <a href="T_Vanara_PInvoke_SYSTEMTIME">SYSTEMTIME</a> is greater than or equal to another specified <a href="T_Vanara_PInvoke_SYSTEMTIME">SYSTEMTIME</a>.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static bool operator >=(
	SYSTEMTIME s1,
	SYSTEMTIME s2
)
```

**VB**<br />
``` VB
Public Shared Operator >= ( 
	s1 As SYSTEMTIME,
	s2 As SYSTEMTIME
) As Boolean
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinBase/SYSTEMTIME.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>s1</dt><dd>Type: <a href="T_Vanara_PInvoke_SYSTEMTIME">Vanara.PInvoke.SYSTEMTIME</a><br />The first <a href="T_Vanara_PInvoke_SYSTEMTIME">SYSTEMTIME</a> value.</dd><dt>s2</dt><dd>Type: <a href="T_Vanara_PInvoke_SYSTEMTIME">Vanara.PInvoke.SYSTEMTIME</a><br />The second <a href="T_Vanara_PInvoke_SYSTEMTIME">SYSTEMTIME</a> value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if *s1* is greater than or equal to *s2*; otherwise, `false`.

## See Also


#### Reference
<a href="T_Vanara_PInvoke_SYSTEMTIME">SYSTEMTIME Structure</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />