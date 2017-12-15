# DesktopWindowManager.EnableBlurBehind Method (IWin32Window, Graphics, Region, Boolean, Boolean)
 

Enable the Aero "Blur Behind" effect on a specific region of a drawing area. Background must be black.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static void EnableBlurBehind(
	this IWin32Window window,
	Graphics graphics,
	Region region,
	bool enabled,
	bool transitionOnMaximized
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub EnableBlurBehind ( 
	window As IWin32Window,
	graphics As Graphics,
	region As Region,
	enabled As Boolean,
	transitionOnMaximized As Boolean
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/DesktopWindowManager.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>window</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/215475ec" target="_blank">System.Windows.Forms.IWin32Window</a><br />The window.</dd><dt>graphics</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ac148eb3" target="_blank">System.Drawing.Graphics</a><br />The graphics area on which the region resides.</dd><dt>region</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/3x5499zt" target="_blank">System.Drawing.Region</a><br />The region within the client area to apply the blur behind.</dd><dt>enabled</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`true` to enable blur behind for this region, `false` to disable it.</dd><dt>transitionOnMaximized</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`true` if the window's colorization should transition to match the maximized windows; otherwise, `false`.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/215475ec" target="_blank">IWin32Window</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_DesktopWindowManager">DesktopWindowManager Class</a><br /><a href="Overload_Vanara_Windows_Forms_DesktopWindowManager_EnableBlurBehind">EnableBlurBehind Overload</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />