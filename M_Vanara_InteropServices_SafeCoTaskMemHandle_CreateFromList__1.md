# SafeCoTaskMemHandle.CreateFromList(*T*) Method 
 

Allocates from unmanaged memory to represent a structure with a variable length array at the end and marshal these structure elements. It is the callers responsibility to marshal what precedes the trailing array into the unmanaged memory. ONLY structures with attribute StructLayout of LayoutKind.Sequential are supported.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public static SafeCoTaskMemHandle CreateFromList<T>(
	IEnumerable<T> values,
	int count = -1,
	int prefixBytes = 0
)

```

**VB**<br />
``` VB
Public Shared Function CreateFromList(Of T) ( 
	values As IEnumerable(Of T),
	Optional count As Integer = -1,
	Optional prefixBytes As Integer = 0
) As SafeCoTaskMemHandle
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/SafeCoTaskMemHandle.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>values</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*T*)<br />Collection of structure objects</dd><dt>count (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of items in *values*. Setting this value to -1 will cause the method to get the count by iterating through *values*.</dd><dt>prefixBytes (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of bytes preceding the trailing array of structures</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of the trailing array of structures</dd></dl>

#### Return Value
Type: <a href="T_Vanara_InteropServices_SafeCoTaskMemHandle">SafeCoTaskMemHandle</a><br /><a href="T_Vanara_InteropServices_SafeCoTaskMemHandle">SafeCoTaskMemHandle</a> object to an native (unmanaged) structure with a trail array of structures

## See Also


#### Reference
<a href="T_Vanara_InteropServices_SafeCoTaskMemHandle">SafeCoTaskMemHandle Class</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />