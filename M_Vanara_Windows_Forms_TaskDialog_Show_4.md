# TaskDialog.Show Method (IWin32Window, String, String, String[], TaskDialogIcon)
 

Displays a task dialog in front of the specified window and with the specified main instruction, caption, custom buttons, and icon.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static int Show(
	IWin32Window win32Window,
	string mainInstruction,
	string caption,
	string[] buttons,
	TaskDialogIcon icon = TaskDialogIcon.None
)
```

**VB**<br />
``` VB
Public Shared Function Show ( 
	win32Window As IWin32Window,
	mainInstruction As String,
	caption As String,
	buttons As String(),
	Optional icon As TaskDialogIcon = TaskDialogIcon.None
) As Integer
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Dialogs/TaskDialog/TaskDialog.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>win32Window</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/215475ec" target="_blank">System.Windows.Forms.IWin32Window</a><br />An implementation of <a href="http://msdn2.microsoft.com/en-us/library/215475ec" target="_blank">IWin32Window</a> that will own the modal dialog box.</dd><dt>mainInstruction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The text to display as the main instruction.</dd><dt>caption</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The text to display in the title bar.</dd><dt>buttons</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />One or more strings to display on separate Command Link buttons in the task dialog. To specify a secondary string within a button string, include a line-feed "\n" character.</dd><dt>icon (Optional)</dt><dd>Type: <a href="T_Vanara_Windows_Forms_TaskDialogIcon">Vanara.Windows.Forms.TaskDialogIcon</a><br />One of the <a href="T_Vanara_Windows_Forms_TaskDialogIcon">TaskDialogIcon</a> values that specifies which icon to display in the task dialog.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The value of the button clicked starting with 101. Each subsequent button's id will increment by 1. (e.g. Three strings for buttons would have the identifiers of 101, 102, and 103.).

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_TaskDialog">TaskDialog Class</a><br /><a href="Overload_Vanara_Windows_Forms_TaskDialog_Show">Show Overload</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />