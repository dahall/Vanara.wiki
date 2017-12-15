# ControlExtension.BuildTextFormatFlags Method 
 

Builds the <a href="http://msdn2.microsoft.com/en-us/library/63ykz3w5" target="_blank">TextFormatFlags</a> based on this control's values.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static TextFormatFlags BuildTextFormatFlags(
	this Control ctrl,
	bool singleLine = true
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function BuildTextFormatFlags ( 
	ctrl As Control,
	Optional singleLine As Boolean = true
) As TextFormatFlags
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Extensions/ControlExtension.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>ctrl</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/36cd312w" target="_blank">System.Windows.Forms.Control</a><br />The control.</dd><dt>singleLine (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if set to `true` text is in a single line.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/63ykz3w5" target="_blank">TextFormatFlags</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/63ykz3w5" target="_blank">TextFormatFlags</a> value for this control.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/36cd312w" target="_blank">Control</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Vanara_Extensions_ControlExtension">ControlExtension Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />