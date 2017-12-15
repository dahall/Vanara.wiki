# EnumExtensions.GetDescription(*T*) Method 
 

Gets the description supplied by a <a href="http://msdn2.microsoft.com/en-us/library/xwb66ftt" target="_blank">DescriptionAttribute</a> if one is set.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static string GetDescription<T>(
	this T value
)
where T : struct, new(), IConvertible

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetDescription(Of T As {Structure, New, IConvertible}) ( 
	value As T
) As String
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/Extensions/EnumExtensions.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: *T*<br />The enumerated value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The enumerated type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The description, or `null` if one is not set.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Vanara_Extensions_EnumExtensions">EnumExtensions Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />