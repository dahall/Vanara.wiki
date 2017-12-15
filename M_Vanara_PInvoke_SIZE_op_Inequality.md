# SIZE.Inequality Operator 
 

Tests whether two <a href="T_Vanara_PInvoke_SIZE">SIZE</a> structures are different.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static bool operator !=(
	SIZE sz1,
	SIZE sz2
)
```

**VB**<br />
``` VB
Public Shared Operator <> ( 
	sz1 As SIZE,
	sz2 As SIZE
) As Boolean
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinDef/SIZE.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>sz1</dt><dd>Type: <a href="T_Vanara_PInvoke_SIZE">Vanara.PInvoke.SIZE</a><br />The <a href="T_Vanara_PInvoke_SIZE">SIZE</a> structure on the left side of the inequality operator.</dd><dt>sz2</dt><dd>Type: <a href="T_Vanara_PInvoke_SIZE">Vanara.PInvoke.SIZE</a><br />The <a href="T_Vanara_PInvoke_SIZE">SIZE</a> structure on the right side of the inequality operator.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if *sz1* and *sz2* differ either in width or height; otherwise, `false`.

## See Also


#### Reference
<a href="T_Vanara_PInvoke_SIZE">SIZE Structure</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />