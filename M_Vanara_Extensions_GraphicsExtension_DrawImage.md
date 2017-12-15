# GraphicsExtension.DrawImage Method 
 

Draws image with specified parameters.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static void DrawImage(
	this Graphics graphics,
	Image image,
	Rectangle destination,
	Rectangle source,
	ContentAlignment alignment = ContentAlignment.TopLeft,
	float transparency = 1f,
	bool grayscale = false
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub DrawImage ( 
	graphics As Graphics,
	image As Image,
	destination As Rectangle,
	source As Rectangle,
	Optional alignment As ContentAlignment = ContentAlignment.TopLeft,
	Optional transparency As Single = 1F,
	Optional grayscale As Boolean = false
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Extensions/GraphicsExtension.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>graphics</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ac148eb3" target="_blank">System.Drawing.Graphics</a><br />Graphics on which to draw image</dd><dt>image</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k7e7b2kd" target="_blank">System.Drawing.Image</a><br />Image to be drawn</dd><dt>destination</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">System.Drawing.Rectangle</a><br />Bounding rectangle for the image</dd><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">System.Drawing.Rectangle</a><br />Source rectangle of the image</dd><dt>alignment (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/7ded0ec2" target="_blank">System.Drawing.ContentAlignment</a><br />Alignment specifying how image will be aligned against the bounding rectangle</dd><dt>transparency (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">System.Single</a><br />Transparency for the image</dd><dt>grayscale (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Value indicating if the image should be gray scaled</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/ac148eb3" target="_blank">Graphics</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Vanara_Extensions_GraphicsExtension">GraphicsExtension Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />