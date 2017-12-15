# VisualStylesRendererExtension.DrawGlassBackground Method 
 

Draws the background image of the current visual style element onto a glass background within the specified bounding rectangle and optionally clipped to the specified clipping rectangle.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static void DrawGlassBackground(
	this VisualStyleRenderer rnd,
	IDeviceContext dc,
	Rectangle bounds,
	Nullable<Rectangle> clipRectangle = null,
	bool rightToLeft = false
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub DrawGlassBackground ( 
	rnd As VisualStyleRenderer,
	dc As IDeviceContext,
	bounds As Rectangle,
	Optional clipRectangle As Nullable(Of Rectangle) = Nothing,
	Optional rightToLeft As Boolean = false
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Extensions/VisualStylesRendererExtension.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>rnd</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6tzc66d" target="_blank">System.Windows.Forms.VisualStyles.VisualStyleRenderer</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/s6tzc66d" target="_blank">VisualStyleRenderer</a> instance.</dd><dt>dc</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/43zaxb10" target="_blank">System.Drawing.IDeviceContext</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/43zaxb10" target="_blank">IDeviceContext</a> used to draw the background image.</dd><dt>bounds</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">System.Drawing.Rectangle</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">Rectangle</a> in which the background image is drawn.</dd><dt>clipRectangle (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">System.Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">Rectangle</a>)<br />A <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">Rectangle</a> that defines a clipping rectangle for the drawing operation.</dd><dt>rightToLeft (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If set to `true` flip the image for right to left layout.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s6tzc66d" target="_blank">VisualStyleRenderer</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Vanara_Extensions_VisualStylesRendererExtension">VisualStylesRendererExtension Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />