# VisualStylesRendererExtension.GetFont2 Method 
 

Returns the value of the specified font property for the current visual style element.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static Font GetFont2(
	this VisualStyleRenderer rnd,
	IDeviceContext dc = null,
	Font defaultValue = null
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetFont2 ( 
	rnd As VisualStyleRenderer,
	Optional dc As IDeviceContext = Nothing,
	Optional defaultValue As Font = Nothing
) As Font
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Extensions/VisualStylesRendererExtension.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>rnd</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6tzc66d" target="_blank">System.Windows.Forms.VisualStyles.VisualStyleRenderer</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/s6tzc66d" target="_blank">VisualStyleRenderer</a> instance.</dd><dt>dc (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/43zaxb10" target="_blank">System.Drawing.IDeviceContext</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/43zaxb10" target="_blank">IDeviceContext</a> used to draw the text.</dd><dt>defaultValue (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/hcb9kaf8" target="_blank">System.Drawing.Font</a><br />A value to return if the system has no font defined for this <a href="http://msdn2.microsoft.com/en-us/library/s6tzc66d" target="_blank">VisualStyleRenderer</a> instance.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/hcb9kaf8" target="_blank">Font</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/hcb9kaf8" target="_blank">Font</a> that contains the value of the property specified by the prop parameter for the current visual style element.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s6tzc66d" target="_blank">VisualStyleRenderer</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Vanara_Extensions_VisualStylesRendererExtension">VisualStylesRendererExtension Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />