# TaskDialog.DefaultRadioButton Property 
 

Indicates the default radio button for the dialog. This may be any of the values specified in ButtonId members of one of the TaskDialogButton structures in the RadioButtons array. If this member is zero or its value does not correspond to any radio button ID in the dialog, then the first button in RadioButtons will be the default. The property NoDefaultRadioButton can be set to have no default.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public int DefaultRadioButton { get; set; }
```

**VB**<br />
``` VB
Public Property DefaultRadioButton As Integer
	Get
	Set
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Dialogs/TaskDialog/TaskDialog.cs" title="View the source code">View Source</a><br />

#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_TaskDialog">TaskDialog Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />