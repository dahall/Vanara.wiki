# DesktopWindowManager.SetWindowAttribute(*T*) Method 
 

Sets the specified window attribute through the Desktop Window Manager (DWM).

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static void SetWindowAttribute<T>(
	this IWin32Window window,
	DesktopWindowManager.SetWindowAttr attribute,
	T value
)
where T : struct, new()

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub SetWindowAttribute(Of T As {Structure, New}) ( 
	window As IWin32Window,
	attribute As DesktopWindowManager.SetWindowAttr,
	value As T
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/DesktopWindowManager.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>window</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/215475ec" target="_blank">System.Windows.Forms.IWin32Window</a><br />The window.</dd><dt>attribute</dt><dd>Type: <a href="T_Vanara_Windows_Forms_DesktopWindowManager_SetWindowAttr">Vanara.Windows.Forms.DesktopWindowManager.SetWindowAttr</a><br />The attribute.</dd><dt>value</dt><dd>Type: *T*<br />The value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:Vanara.Windows.Forms.DesktopWindowManager.SetWindowAttribute``1(System.Windows.Forms.IWin32Window,Vanara.Windows.Forms.DesktopWindowManager.SetWindowAttr,``0)"\]</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/215475ec" target="_blank">IWin32Window</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_DesktopWindowManager">DesktopWindowManager Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />