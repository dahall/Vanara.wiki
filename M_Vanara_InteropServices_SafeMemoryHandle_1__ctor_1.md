# SafeMemoryHandle(*TMem*) Constructor (Int32)
 

Initializes a new instance of the <a href="T_Vanara_InteropServices_SafeMemoryHandle_1">SafeMemoryHandle(TMem)</a> class.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
protected SafeMemoryHandle(
	int size = 0
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	Optional size As Integer = 0
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/SafeMemoryHandle.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>size (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The size of memory to allocate, in bytes.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>size - The value of this argument must be non-negative</td></tr></table>

## See Also


#### Reference
<a href="T_Vanara_InteropServices_SafeMemoryHandle_1">SafeMemoryHandle(TMem) Class</a><br /><a href="Overload_Vanara_InteropServices_SafeMemoryHandle_1__ctor">SafeMemoryHandle(TMem) Overload</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />