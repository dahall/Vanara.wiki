# GraphicsExtension.Resize Method 
 

Resize the image to the specified width and height.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static Bitmap Resize(
	this Image image,
	int width,
	int height,
	InterpolationMode mode = InterpolationMode.HighQualityBicubic
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Resize ( 
	image As Image,
	width As Integer,
	height As Integer,
	Optional mode As InterpolationMode = InterpolationMode.HighQualityBicubic
) As Bitmap
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Extensions/GraphicsExtension.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>image</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k7e7b2kd" target="_blank">System.Drawing.Image</a><br />The image to resize.</dd><dt>width</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The width to resize to.</dd><dt>height</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The height to resize to.</dd><dt>mode (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctsa3xwk" target="_blank">System.Drawing.Drawing2D.InterpolationMode</a><br />The interpolation mode to use in the resampling.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a><br />The resized image.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/k7e7b2kd" target="_blank">Image</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Vanara_Extensions_GraphicsExtension">GraphicsExtension Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />