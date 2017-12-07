# MarshalingStream.Write Method (Byte[], Int32, Int32)
 

Writes a sequence of bytes to the current stream and advances the current position within this stream by the number of bytes written.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public override void Write(
	byte[] buffer,
	int offset,
	int count
)
```

**VB**<br />
``` VB
Public Overrides Sub Write ( 
	buffer As Byte(),
	offset As Integer,
	count As Integer
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/MarshalingStream.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />An array of bytes. This method copies *count* bytes from *buffer* to the current stream.</dd><dt>offset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based byte offset in *buffer* at which to begin copying bytes to the current stream.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of bytes to be written to the current stream.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>buffer</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td /></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td /></tr></table>

## See Also


#### Reference
<a href="T_Vanara_InteropServices_MarshalingStream">MarshalingStream Class</a><br /><a href="Overload_Vanara_InteropServices_MarshalingStream_Write">Write Overload</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />