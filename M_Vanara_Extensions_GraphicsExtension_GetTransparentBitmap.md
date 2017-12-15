# GraphicsExtension.GetTransparentBitmap Method 
 

Gets a transparent bitmap given two non-transparent bitmaps drawn against a white and black background respectively.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static Bitmap GetTransparentBitmap(
	Bitmap whiteBmp,
	Bitmap blackBmp
)
```

**VB**<br />
``` VB
Public Shared Function GetTransparentBitmap ( 
	whiteBmp As Bitmap,
	blackBmp As Bitmap
) As Bitmap
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Extensions/GraphicsExtension.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>whiteBmp</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">System.Drawing.Bitmap</a><br />A non-transparent bitmap drawn against a white background.</dd><dt>blackBmp</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">System.Drawing.Bitmap</a><br />A non-transparent bitmap drawn against a black background.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a><br />A 32-bit bitmap with an alpha channel values that are set based on white and black bitmap interpolation.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>Bitmaps must be of the same size and their pixel format must be Format32bppArgb.</td></tr></table>

## See Also


#### Reference
<a href="T_Vanara_Extensions_GraphicsExtension">GraphicsExtension Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />