# FolderBrowserDialog.RunDialog Method 
 

Shows the dialog box to let the user browse for and select a folder.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
protected override bool RunDialog(
	IntPtr parentWindowHandle
)
```

**VB**<br />
``` VB
Protected Overrides Function RunDialog ( 
	parentWindowHandle As IntPtr
) As Boolean
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Dialogs/FolderBrowserDialog.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>parentWindowHandle</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />The HWND of the parent window.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />The selected folder or `null` if no folder was selected by the user.

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_FolderBrowserDialog">FolderBrowserDialog Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />