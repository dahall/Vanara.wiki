# TaskDialog.TaskDialogResult.SelectedRadioButton Property 
 

If a radio button was supplied and selected, gets the value of the selected radio button's identifier.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public int SelectedRadioButton { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property SelectedRadioButton As Integer
	Get
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Dialogs/TaskDialog/TaskDialog.cs" title="View the source code">View Source</a><br />

#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The selected radio button id. A value of `0` indicates that no radio button was selected or the task dialog was cancelled.

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_TaskDialog_TaskDialogResult">TaskDialog.TaskDialogResult Structure</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />