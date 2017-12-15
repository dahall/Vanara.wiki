# SafeMemoryHandle(*TMem*) Constructor (Byte[])
 

Allocates from unmanaged memory to represent an array of pointers and marshals the unmanaged pointers (IntPtr) to the native array equivalent.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
protected SafeMemoryHandle(
	byte[] bytes
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	bytes As Byte()
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/SafeMemoryHandle.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>bytes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Array of unmanaged pointers</dd></dl>

#### Return Value
Type: <br />SafeHGlobalHandle object to an native (unmanaged) array of pointers

## See Also


#### Reference
<a href="T_Vanara_InteropServices_SafeMemoryHandle_1">SafeMemoryHandle(TMem) Class</a><br /><a href="Overload_Vanara_InteropServices_SafeMemoryHandle_1__ctor">SafeMemoryHandle(TMem) Overload</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />