# InteropExtensions.MarshalToPtr(*T*) Method (IEnumerable(*T*), IntPtr, Int32)
 

Marshals data from a managed list of specified type to a pre-allocated unmanaged block of memory.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static void MarshalToPtr<T>(
	this IEnumerable<T> items,
	IntPtr ptr,
	int prefixBytes = 0
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub MarshalToPtr(Of T) ( 
	items As IEnumerable(Of T),
	ptr As IntPtr,
	Optional prefixBytes As Integer = 0
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/Extensions/InteropExtensions.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>items</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*T*)<br />The enumerated list of items to marshal.</dd><dt>ptr</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />A pointer to a pre-allocated block of memory. The allocated memory must be sufficient to hold the size of *T* times the number of items in the enumeration plus the number of bytes specified by *prefixBytes*.</dd><dt>prefixBytes (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of bytes to skip before writing the first element of *items*.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>A type of the enumerated managed object that holds the data to be marshaled. The object must be a structure or an instance of a formatted class.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Vanara_Extensions_InteropExtensions">InteropExtensions Class</a><br /><a href="Overload_Vanara_Extensions_InteropExtensions_MarshalToPtr">MarshalToPtr Overload</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />