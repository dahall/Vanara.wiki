# VisualStylesRendererExtension.DrawGlassImage Method (VisualStyleRenderer, Graphics, Rectangle, Image, Boolean)
 

Draws the specified image within the specified bounds on a glass background.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static void DrawGlassImage(
	this VisualStyleRenderer rnd,
	Graphics g,
	Rectangle bounds,
	Image image,
	bool disabled = false
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub DrawGlassImage ( 
	rnd As VisualStyleRenderer,
	g As Graphics,
	bounds As Rectangle,
	image As Image,
	Optional disabled As Boolean = false
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Extensions/VisualStylesRendererExtension.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>rnd</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6tzc66d" target="_blank">System.Windows.Forms.VisualStyles.VisualStyleRenderer</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/s6tzc66d" target="_blank">VisualStyleRenderer</a> instance.</dd><dt>g</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ac148eb3" target="_blank">System.Drawing.Graphics</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/ac148eb3" target="_blank">Graphics</a> used to draw the image.</dd><dt>bounds</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">System.Drawing.Rectangle</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">Rectangle</a> in which the image is drawn.</dd><dt>image</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k7e7b2kd" target="_blank">System.Drawing.Image</a><br />An <a href="http://msdn2.microsoft.com/en-us/library/syz61hka" target="_blank">ImageList</a> that contains the <a href="http://msdn2.microsoft.com/en-us/library/k7e7b2kd" target="_blank">Image</a> to draw.</dd><dt>disabled (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if set to `true` draws the image in a disabled state using the <a href="http://msdn2.microsoft.com/en-us/library/x0caz514" target="_blank">DrawImageDisabled(Graphics, Image, Int32, Int32, Color)</a> method.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s6tzc66d" target="_blank">VisualStyleRenderer</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Vanara_Extensions_VisualStylesRendererExtension">VisualStylesRendererExtension Class</a><br /><a href="Overload_Vanara_Extensions_VisualStylesRendererExtension_DrawGlassImage">DrawGlassImage Overload</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />