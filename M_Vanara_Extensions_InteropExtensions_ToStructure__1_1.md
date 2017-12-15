# InteropExtensions.ToStructure(*T*) Method (IntPtr, *T*)
 

Marshals data from an unmanaged block of memory to a managed object.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static T ToStructure<T>(
	this IntPtr ptr,
	T instance
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function ToStructure(Of T) ( 
	ptr As IntPtr,
	instance As T
) As T
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/Extensions/InteropExtensions.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>ptr</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />A pointer to an unmanaged block of memory.</dd><dt>instance</dt><dd>Type: *T*<br />The object to which the data is to be copied. This must be an instance of a formatted class.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the object to which the data is to be copied. This must be a formatted class.</dd></dl>

#### Return Value
Type: *T*<br />A managed object that contains the data that the *ptr* parameter points to.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Vanara_Extensions_InteropExtensions">InteropExtensions Class</a><br /><a href="Overload_Vanara_Extensions_InteropExtensions_ToStructure">ToStructure Overload</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />