# ReflectionExtensions.InvokeMethod(*T*) Method (Type, Object[], String, Object[])
 

Invokes a named method on a created instance of a type with parameters.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static T InvokeMethod<T>(
	this Type type,
	Object[] instArgs,
	string methodName,
	params Object[] args
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function InvokeMethod(Of T) ( 
	type As Type,
	instArgs As Object(),
	methodName As String,
	ParamArray args As Object()
) As T
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/Extensions/ReflectionExtensions.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />The type to be instantiated and then used to invoke the method.</dd><dt>instArgs</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />The arguments to supply to the constructor.</dd><dt>methodName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the method.</dd><dt>args</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />The arguments to provide to the method invocation.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The expected type of the method's return value.</dd></dl>

#### Return Value
Type: *T*<br />The value returned from the method.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions Class</a><br /><a href="Overload_Vanara_Extensions_ReflectionExtensions_InvokeMethod">InvokeMethod Overload</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />