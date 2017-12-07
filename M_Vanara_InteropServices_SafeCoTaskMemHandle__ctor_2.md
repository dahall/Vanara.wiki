# SafeCoTaskMemHandle Constructor (IntPtr, Int32, Boolean)
 

Initializes a new instance of the <a href="T_Vanara_InteropServices_SafeCoTaskMemHandle">SafeCoTaskMemHandle</a> class.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public SafeCoTaskMemHandle(
	IntPtr handle,
	int size,
	bool ownsHandle = true
)
```

**VB**<br />
``` VB
Public Sub New ( 
	handle As IntPtr,
	size As Integer,
	Optional ownsHandle As Boolean = true
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/SafeCoTaskMemHandle.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>handle</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />The handle.</dd><dt>size</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The size of memory allocated to the handle, in bytes.</dd><dt>ownsHandle (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if set to `true` if this class is responsible for freeing the memory on disposal.</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_InteropServices_SafeCoTaskMemHandle">SafeCoTaskMemHandle Class</a><br /><a href="Overload_Vanara_InteropServices_SafeCoTaskMemHandle__ctor">SafeCoTaskMemHandle Overload</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />