# PinnedObject Constructor (Object, Int32)
 

Initializes a new instance of the <a href="T_Vanara_InteropServices_PinnedObject">PinnedObject</a> class.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public PinnedObject(
	Object obj,
	int offset = 0
)
```

**VB**<br />
``` VB
Public Sub New ( 
	obj As Object,
	Optional offset As Integer = 0
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/PinnedObject.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The object to pin.</dd><dt>offset (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The offset into the pinned bytes used to return a pointer.</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_InteropServices_PinnedObject">PinnedObject Class</a><br /><a href="Overload_Vanara_InteropServices_PinnedObject__ctor">PinnedObject Overload</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />