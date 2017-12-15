# MarshalingStream.Read(*T*) Method 
 

Reads a blittable type from the current stream and advances the position within the stream by the number of bytes read.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public T Read<T>()

```

**VB**<br />
``` VB
Public Function Read(Of T) As T
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/MarshalingStream.cs" title="View the source code">View Source</a><br />

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the object to read.</dd></dl>

#### Return Value
Type: *T*<br />An object of type *T*.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>Type to be read must be blittable. - T</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td /></tr></table>

## See Also


#### Reference
<a href="T_Vanara_InteropServices_MarshalingStream">MarshalingStream Class</a><br /><a href="Overload_Vanara_InteropServices_MarshalingStream_Read">Read Overload</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />