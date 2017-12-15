# TaskDialog.RunDialog Method 
 

The required implementation of CommonDialog that shows the Task Dialog.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
protected override bool RunDialog(
	IntPtr hwndOwner
)
```

**VB**<br />
``` VB
Protected Overrides Function RunDialog ( 
	hwndOwner As IntPtr
) As Boolean
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Dialogs/TaskDialog/TaskDialog.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>hwndOwner</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />Owner window. This can be null.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />If this method returns true, then ShowDialog will return DialogResult.OK. If this method returns false, then ShowDialog will return DialogResult.Cancel. The user of this class must use the TaskDialogResult member to get more information.

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_TaskDialog">TaskDialog Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />