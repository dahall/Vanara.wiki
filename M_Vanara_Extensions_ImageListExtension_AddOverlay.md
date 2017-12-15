# ImageListExtension.AddOverlay Method 
 

Adds the specified image to the ImageList as an overlay, using the specified color to determine transparency.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static int AddOverlay(
	this ImageList imageList,
	Image value,
	Color transparentColor
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function AddOverlay ( 
	imageList As ImageList,
	value As Image,
	transparentColor As Color
) As Integer
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Extensions/ImageListExtension.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>imageList</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/syz61hka" target="_blank">System.Windows.Forms.ImageList</a><br />The image list.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k7e7b2kd" target="_blank">System.Drawing.Image</a><br />A Bitmap of the image to add to the list.</dd><dt>transparentColor</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />The color to use as the transparent color within the Bitmap.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The 1 based index of the overlay.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/syz61hka" target="_blank">ImageList</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/tac3tbxc" target="_blank">Win32Exception</a></td><td>The image cannot be added as an overlay.</td></tr></table>

## See Also


#### Reference
<a href="T_Vanara_Extensions_ImageListExtension">ImageListExtension Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />