# SafeByteArray.IndexOf Method 
 

Determines the index of a specific item in the IList(T).

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public int IndexOf(
	byte item
)
```

**VB**<br />
``` VB
Public Function IndexOf ( 
	item As Byte
) As Integer
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/SafeByteArray.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The object to locate in the IList(T).</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The index of *item* if found in the list; otherwise, -1.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/3w0148af" target="_blank">IList(T).IndexOf(T)</a><br />

## See Also


#### Reference
<a href="T_Vanara_InteropServices_SafeByteArray">SafeByteArray Class</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />