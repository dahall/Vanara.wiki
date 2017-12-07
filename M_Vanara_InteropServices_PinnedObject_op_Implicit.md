# PinnedObject&nbsp;Implicit Conversion (PinnedObject to IntPtr)
 

Get a pointer ( <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>) to the pinned memory of the object with any preset offset.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public static implicit operator IntPtr (
	PinnedObject ap
)
```

**VB**<br />
``` VB
Public Shared Widening Operator CType ( 
	ap As PinnedObject
) As IntPtr
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/PinnedObject.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>ap</dt><dd>Type: <a href="T_Vanara_InteropServices_PinnedObject">Vanara.InteropServices.PinnedObject</a><br />The <a href="T_Vanara_InteropServices_PinnedObject">PinnedObject</a> instance.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a><br />The result of the conversion.

## See Also


#### Reference
<a href="T_Vanara_InteropServices_PinnedObject">PinnedObject Class</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />