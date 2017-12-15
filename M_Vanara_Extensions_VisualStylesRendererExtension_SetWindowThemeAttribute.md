# VisualStylesRendererExtension.SetWindowThemeAttribute Method 
 

Sets attributes to control how visual styles are applied to a specified window.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static void SetWindowThemeAttribute(
	this IWin32Window window,
	WindowThemeNonClientAttributes attr,
	bool enable = true
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub SetWindowThemeAttribute ( 
	window As IWin32Window,
	attr As WindowThemeNonClientAttributes,
	Optional enable As Boolean = true
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Extensions/VisualStylesRendererExtension.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>window</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/215475ec" target="_blank">System.Windows.Forms.IWin32Window</a><br />The window.</dd><dt>attr</dt><dd>Type: WindowThemeNonClientAttributes<br />The attributes to apply or disable.</dd><dt>enable (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if set to `true` enable the attribute, otherwise disable it.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/215475ec" target="_blank">IWin32Window</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Vanara_Extensions_VisualStylesRendererExtension">VisualStylesRendererExtension Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />