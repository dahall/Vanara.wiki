# GraphicsExtension.AddRoundedRectangle Method 
 

Appends a rounded rectangle path to the current figure.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static void AddRoundedRectangle(
	this GraphicsPath gp,
	RectangleF rect,
	SizeF arcSize,
	Corners corners = Corners.All
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub AddRoundedRectangle ( 
	gp As GraphicsPath,
	rect As RectangleF,
	arcSize As SizeF,
	Optional corners As Corners = Corners.All
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Extensions/GraphicsExtension.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>gp</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/fbkz3sfb" target="_blank">System.Drawing.Drawing2D.GraphicsPath</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/fbkz3sfb" target="_blank">GraphicsPath</a> instance.</dd><dt>rect</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/kwafa1d7" target="_blank">System.Drawing.RectangleF</a><br />The bounding <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">Rectangle</a> for the rounded rectangle.</dd><dt>arcSize</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/sd1tsk45" target="_blank">System.Drawing.SizeF</a><br />Size of the arc for each corner.</dd><dt>corners (Optional)</dt><dd>Type: <a href="T_Vanara_Extensions_Corners">Vanara.Extensions.Corners</a><br />Specifies which corners to curve. The default is `All`.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/fbkz3sfb" target="_blank">GraphicsPath</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Vanara_Extensions_GraphicsExtension">GraphicsExtension Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />