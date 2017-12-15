# TaskDialogButton Constructor (String, Int32)
 

Initialize the custom button.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public TaskDialogButton(
	string text,
	int id = -1
)
```

**VB**<br />
``` VB
Public Sub New ( 
	text As String,
	Optional id As Integer = -1
)
```


#### Parameters
&nbsp;<dl><dt>text</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The string that appears on the button.</dd><dt>id (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The ID of the button. This value is returned by TaskDialog.Show when the button is clicked. Typically this will be a value in the DialogResult enum. Specifying a value of (-1) will insert a potentially non-unique value.</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_TaskDialogButton">TaskDialogButton Class</a><br /><a href="Overload_Vanara_Windows_Forms_TaskDialogButton__ctor">TaskDialogButton Overload</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />