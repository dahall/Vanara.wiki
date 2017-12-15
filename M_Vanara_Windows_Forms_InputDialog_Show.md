# InputDialog.Show Method (String, String, Object, Image, Int32)
 

Displays an input dialog with the specified prompt, caption, data, and image.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static DialogResult Show(
	string prompt,
	string caption,
	ref Object data,
	Image image = null,
	int width = 0
)
```

**VB**<br />
``` VB
Public Shared Function Show ( 
	prompt As String,
	caption As String,
	ByRef data As Object,
	Optional image As Image = Nothing,
	Optional width As Integer = 0
) As DialogResult
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Dialogs/InputDialog.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>prompt</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The text prompt to display above all input options. This value can be `null`.</dd><dt>caption</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The caption for the dialog.</dd><dt>data</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The data for the input. The data type will determine the type of input mechanism displayed. For simple types, a <a href="http://msdn2.microsoft.com/en-us/library/48deaakc" target="_blank">TextBox</a> with validation, or a <a href="http://msdn2.microsoft.com/en-us/library/0e2txhtd" target="_blank">CheckBox</a> or a <a href="http://msdn2.microsoft.com/en-us/library/t14e0ws8" target="_blank">ComboBox</a> will be displayed. For classes and structures, all of the public, top-level, fields and properties will have input mechanisms shown for each. See Remarks for more detail.</dd><dt>image (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k7e7b2kd" target="_blank">System.Drawing.Image</a><br />The image to display on the top left corner of the dialog. This value can be `null` to display no image.</dd><dt>width (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The desired width of the InternalInputDialog. A value of `0` indicates a default width.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5ahe29t9" target="_blank">DialogResult</a><br />Either <a href="http://msdn2.microsoft.com/en-us/library/5ahe29t9" target="_blank">OK</a> or <a href="http://msdn2.microsoft.com/en-us/library/5ahe29t9" target="_blank">Cancel</a>. On OK, the *data* parameter will include the updated values from the InternalInputDialog.

## Remarks


## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_InputDialog">InputDialog Class</a><br /><a href="Overload_Vanara_Windows_Forms_InputDialog_Show">Show Overload</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />