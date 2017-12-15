# MarshalingStream.SetLength Method 
 

Sets the length of the current stream.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public override void SetLength(
	long value
)
```

**VB**<br />
``` VB
Public Overrides Sub SetLength ( 
	value As Long
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/MarshalingStream.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />The desired length of the current stream in bytes.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td /></tr></table>

## See Also


#### Reference
<a href="T_Vanara_InteropServices_MarshalingStream">MarshalingStream Class</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />