# MarshalingStream.Read Method (Byte[], Int32, Int32)
 

Reads a sequence of bytes from the current stream and advances the position within the stream by the number of bytes read.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public override int Read(
	byte[] buffer,
	int offset,
	int count
)
```

**VB**<br />
``` VB
Public Overrides Function Read ( 
	buffer As Byte(),
	offset As Integer,
	count As Integer
) As Integer
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/MarshalingStream.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />An array of bytes. When this method returns, the buffer contains the specified byte array with the values between *offset* and ( *offset* + *count* - 1) replaced by the bytes read from the current source.</dd><dt>offset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based byte offset in *buffer* at which to begin storing the data read from the current stream.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The maximum number of bytes to be read from the current stream.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The total number of bytes read into the buffer. This can be less than the number of bytes requested if that many bytes are not currently available, or zero (0) if the end of the stream has been reached.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>buffer</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td /></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td /></tr></table>

## See Also


#### Reference
<a href="T_Vanara_InteropServices_MarshalingStream">MarshalingStream Class</a><br /><a href="Overload_Vanara_InteropServices_MarshalingStream_Read">Read Overload</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />