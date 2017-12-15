# GraphicsExtension.BuildTextFormatFlags Method 
 

Builds a <a href="http://msdn2.microsoft.com/en-us/library/63ykz3w5" target="_blank">TextFormatFlags</a> from a set of variables.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static TextFormatFlags BuildTextFormatFlags(
	ContentAlignment textAlign,
	bool singleLine,
	bool showEllipsis,
	bool useMnemonic,
	RightToLeft rtl,
	bool showKeyboardCues
)
```

**VB**<br />
``` VB
Public Shared Function BuildTextFormatFlags ( 
	textAlign As ContentAlignment,
	singleLine As Boolean,
	showEllipsis As Boolean,
	useMnemonic As Boolean,
	rtl As RightToLeft,
	showKeyboardCues As Boolean
) As TextFormatFlags
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Extensions/GraphicsExtension.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>textAlign</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/7ded0ec2" target="_blank">System.Drawing.ContentAlignment</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/7ded0ec2" target="_blank">ContentAlignment</a> of the text.</dd><dt>singleLine</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if set to `true` if text should be in a single line.</dd><dt>showEllipsis</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if set to `true` if line is trimmed with an ellipsis.</dd><dt>useMnemonic</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if set to `true` to display a mnemonic.</dd><dt>rtl</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/abdy6bx8" target="_blank">System.Windows.Forms.RightToLeft</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/abdy6bx8" target="_blank">RightToLeft</a> value.</dd><dt>showKeyboardCues</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if set to `true` show keyboard cues.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/63ykz3w5" target="_blank">TextFormatFlags</a><br />The resulting <a href="http://msdn2.microsoft.com/en-us/library/63ykz3w5" target="_blank">TextFormatFlags</a>.

## See Also


#### Reference
<a href="T_Vanara_Extensions_GraphicsExtension">GraphicsExtension Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />