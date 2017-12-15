# SafeByteArray.CopyTo Method 
 

Copies the elements of the ICollection(T) to an <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a>, starting at a particular <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> index.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public void CopyTo(
	byte[] array,
	int arrayIndex
)
```

**VB**<br />
``` VB
Public Sub CopyTo ( 
	array As Byte(),
	arrayIndex As Integer
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/SafeByteArray.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>array</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The one-dimensional <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> that is the destination of the elements copied from ICollection(T) . The <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> must have zero-based indexing.</dd><dt>arrayIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based index in *array* at which copying begins.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/0efx51xw" target="_blank">ICollection(T).CopyTo(T[], Int32)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>array</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>array</td></tr></table>

## See Also


#### Reference
<a href="T_Vanara_InteropServices_SafeByteArray">SafeByteArray Class</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />