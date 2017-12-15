# InteropExtensions.MarshalToPtr Method (IEnumerable(String), StringListPackMethod, Func(Int32, IntPtr), Int32, CharSet, Int32)
 

Marshals data from a managed list of strings to an unmanaged block of memory allocated by the *memAlloc* method.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static IntPtr MarshalToPtr(
	this IEnumerable<string> values,
	StringListPackMethod packing,
	Func<int, IntPtr> memAlloc,
	out int bytesAllocated,
	CharSet charSet = CharSet.Auto,
	int prefixBytes = 0
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function MarshalToPtr ( 
	values As IEnumerable(Of String),
	packing As StringListPackMethod,
	memAlloc As Func(Of Integer, IntPtr),
	<OutAttribute> ByRef bytesAllocated As Integer,
	Optional charSet As CharSet = CharSet.Auto,
	Optional prefixBytes As Integer = 0
) As IntPtr
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/Extensions/InteropExtensions.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>values</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />The enumerated list of strings to marshal.</dd><dt>packing</dt><dd>Type: <a href="T_Vanara_InteropServices_StringListPackMethod">Vanara.InteropServices.StringListPackMethod</a><br />The packing type for the strings.</dd><dt>memAlloc</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>, <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>)<br />The function that allocates the memory for the block of strings (typically <a href="http://msdn2.microsoft.com/en-us/library/cxc618y7" target="_blank">AllocCoTaskMem(Int32)</a> or <a href="http://msdn2.microsoft.com/en-us/library/s69bkh17" target="_blank">AllocHGlobal(Int32)</a>.</dd><dt>bytesAllocated</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The bytes allocated by the *memAlloc* method.</dd><dt>charSet (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/aw448d0k" target="_blank">System.Runtime.InteropServices.CharSet</a><br />The character set to use for the strings.</dd><dt>prefixBytes (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of bytes preceding the trailing strings.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a><br />Pointer to the allocated native (unmanaged) array of strings stored using the *packing* model and the character set defined by *charSet*.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Vanara_Extensions_InteropExtensions">InteropExtensions Class</a><br /><a href="Overload_Vanara_Extensions_InteropExtensions_MarshalToPtr">MarshalToPtr Overload</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />