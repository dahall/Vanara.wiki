# GraphicsExtension.GetRectangleFromAlignment Method 
 

Gets the destination rectangle given a source rectangle, alignment and output size.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static Rectangle GetRectangleFromAlignment(
	ContentAlignment alignment,
	Rectangle bounds,
	Size size
)
```

**VB**<br />
``` VB
Public Shared Function GetRectangleFromAlignment ( 
	alignment As ContentAlignment,
	bounds As Rectangle,
	size As Size
) As Rectangle
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Extensions/GraphicsExtension.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>alignment</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/7ded0ec2" target="_blank">System.Drawing.ContentAlignment</a><br />The alignment of the new rectangle.</dd><dt>bounds</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">System.Drawing.Rectangle</a><br />The initial bounding rectangle.</dd><dt>size</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bfwt6fe5" target="_blank">System.Drawing.Size</a><br />The size of the output rectangle.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">Rectangle</a><br />A rectangle of *size* fit into *bounds* according to the alignment specified by *alignment*.

## See Also


#### Reference
<a href="T_Vanara_Extensions_GraphicsExtension">GraphicsExtension Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />