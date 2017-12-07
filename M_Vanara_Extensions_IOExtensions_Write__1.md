# IOExtensions.Write(*T*) Method 
 

Writes the specified structure value of type *T* into a binary stream.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public static void Write<T>(
	this BinaryWriter writer,
	T value
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub Write(Of T) ( 
	writer As BinaryWriter,
	value As T
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/Extensions/IOExtensions.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>writer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ft83zssf" target="_blank">System.IO.BinaryWriter</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/ft83zssf" target="_blank">BinaryWriter</a> instance to write into.</dd><dt>value</dt><dd>Type: *T*<br />The value to write.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the structure value to write.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/ft83zssf" target="_blank">BinaryWriter</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Vanara_Extensions_IOExtensions">IOExtensions Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />