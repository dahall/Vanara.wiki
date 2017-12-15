# VisualStylesRendererExtension.SetWindowTheme Method 
 

Sets the window theme.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static void SetWindowTheme(
	this IWin32Window win,
	string subAppName,
	string[] subIdList = null
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub SetWindowTheme ( 
	win As IWin32Window,
	subAppName As String,
	Optional subIdList As String() = Nothing
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Extensions/VisualStylesRendererExtension.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>win</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/215475ec" target="_blank">System.Windows.Forms.IWin32Window</a><br />The window on which to apply the theme.</dd><dt>subAppName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the sub application. This is the theme name (e.g. "Explorer").</dd><dt>subIdList (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />The sub identifier list. This can be left `null`.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/215475ec" target="_blank">IWin32Window</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Vanara_Extensions_VisualStylesRendererExtension">VisualStylesRendererExtension Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />