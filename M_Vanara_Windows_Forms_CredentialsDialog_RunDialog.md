# CredentialsDialog.RunDialog Method 
 

When overridden in a derived class, specifies a common dialog box.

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

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Dialogs/CredentialsDialog/CredentialsDialog.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>parentWindowHandle</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />A value that represents the window handle of the owner window for the common dialog box.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the dialog box was successfully run; otherwise, false.

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_CredentialsDialog">CredentialsDialog Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />