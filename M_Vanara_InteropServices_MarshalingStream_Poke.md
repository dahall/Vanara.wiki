# MarshalingStream.Poke Method (Byte[], Int64)
 

Pokes the specified buffer at the offset from the starting pointer without changing the <a href="P_Vanara_InteropServices_MarshalingStream_Position">Position</a>.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public void Poke(
	byte[] buffer,
	long offsetFromStart
)
```

**VB**<br />
``` VB
Public Sub Poke ( 
	buffer As Byte(),
	offsetFromStart As Long
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/MarshalingStream.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The buffer.</dd><dt>offsetFromStart</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />The offset from start.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>buffer</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td /></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td /></tr></table>

## See Also


#### Reference
<a href="T_Vanara_InteropServices_MarshalingStream">MarshalingStream Class</a><br /><a href="Overload_Vanara_InteropServices_MarshalingStream_Poke">Poke Overload</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />