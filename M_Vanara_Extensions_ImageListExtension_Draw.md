# ImageListExtension.Draw Method 
 

Draws the image indicated by the given index on the specified <a href="http://msdn2.microsoft.com/en-us/library/ac148eb3" target="_blank">Graphics</a> at the specified location.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static void Draw(
	this ImageList imageList,
	Graphics g,
	Rectangle bounds,
	int index,
	ImageListExtension.ImageListDrawColor bgColor,
	ImageListExtension.ImageListDrawColor fgColor,
	IMAGELISTDRAWFLAGS style = IMAGELISTDRAWFLAGS.ILD_NORMAL,
	int overlayImageIndex = 0
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub Draw ( 
	imageList As ImageList,
	g As Graphics,
	bounds As Rectangle,
	index As Integer,
	bgColor As ImageListExtension.ImageListDrawColor,
	fgColor As ImageListExtension.ImageListDrawColor,
	Optional style As IMAGELISTDRAWFLAGS = IMAGELISTDRAWFLAGS.ILD_NORMAL,
	Optional overlayImageIndex As Integer = 0
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Extensions/ImageListExtension.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>imageList</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/syz61hka" target="_blank">System.Windows.Forms.ImageList</a><br />The image list.</dd><dt>g</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ac148eb3" target="_blank">System.Drawing.Graphics</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/ac148eb3" target="_blank">Graphics</a> to draw on.</dd><dt>bounds</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">System.Drawing.Rectangle</a><br />The bounds in which to draw the image. Set width and height to 0 to draw image at full size.</dd><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index of the image in the ImageList to draw.</dd><dt>bgColor</dt><dd>Type: <a href="T_Vanara_Extensions_ImageListExtension_ImageListDrawColor">Vanara.Extensions.ImageListExtension.ImageListDrawColor</a><br />The background color of the image. This parameter can be a <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">Color</a> value or <a href="F_Vanara_Extensions_ImageListExtension_ImageListDrawColor_None">None</a> so the image is drawn transparently or <a href="F_Vanara_Extensions_ImageListExtension_ImageListDrawColor_Default">Default</a> so the image is drawn using the background color of the image list.</dd><dt>fgColor</dt><dd>Type: <a href="T_Vanara_Extensions_ImageListExtension_ImageListDrawColor">Vanara.Extensions.ImageListExtension.ImageListDrawColor</a><br />The foreground color of the image. This parameter can be a <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">Color</a> value or <a href="F_Vanara_Extensions_ImageListExtension_ImageListDrawColor_None">None</a> so the image is blended with the color of the destination device context or <a href="F_Vanara_Extensions_ImageListExtension_ImageListDrawColor_Default">Default</a> so the image is drawn using the system highlight color as the foreground color.</dd><dt>style (Optional)</dt><dd>Type: IMAGELISTDRAWFLAGS<br />The drawing style.</dd><dt>overlayImageIndex (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Optional index of an overlay image.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/syz61hka" target="_blank">ImageList</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/tac3tbxc" target="_blank">Win32Exception</a></td><td>Unable to draw the image with defined parameters.</td></tr></table>

## See Also


#### Reference
<a href="T_Vanara_Extensions_ImageListExtension">ImageListExtension Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />