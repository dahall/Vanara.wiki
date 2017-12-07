# SafeCoTaskMemHandle Constructor (IntPtr[])
 

Allocates from unmanaged memory to represent an array of pointers and marshals the unmanaged pointers (IntPtr) to the native array equivalent.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public SafeCoTaskMemHandle(
	IntPtr[] values
)
```

**VB**<br />
``` VB
Public Sub New ( 
	values As IntPtr()
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/SafeCoTaskMemHandle.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>values</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a>[]<br />Array of unmanaged pointers</dd></dl>

#### Return Value
Type: <br />SafeCoTaskMemHandle object to an native (unmanaged) array of pointers

## See Also


#### Reference
<a href="T_Vanara_InteropServices_SafeCoTaskMemHandle">SafeCoTaskMemHandle Class</a><br /><a href="Overload_Vanara_InteropServices_SafeCoTaskMemHandle__ctor">SafeCoTaskMemHandle Overload</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />