# InteropExtensions.ToSecureString Method (IntPtr, Int32)
 

Converts a pointer to an unmanaged Unicode string of a specified length to a <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a>.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static SecureString ToSecureString(
	this IntPtr p,
	int length
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function ToSecureString ( 
	p As IntPtr,
	length As Integer
) As SecureString
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/Extensions/InteropExtensions.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>p</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />A pointer to an unmanaged Unicode string.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of Unicode characters in the unmanaged string, excluding any terminating null values.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a> with the contents of the in memory string.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Vanara_Extensions_InteropExtensions">InteropExtensions Class</a><br /><a href="Overload_Vanara_Extensions_InteropExtensions_ToSecureString">ToSecureString Overload</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />