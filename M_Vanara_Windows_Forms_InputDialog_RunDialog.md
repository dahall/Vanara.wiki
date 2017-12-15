# InputDialog.RunDialog Method 
 


This API supports the.NET Framework infrastructure and is not intended to be used directly from your code.

Specifies a common dialog box.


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

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Dialogs/InputDialog.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>hwndOwner</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />A value that represents the window handle of the owner window for the common dialog box.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the data was collected; otherwise, `false`.

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_InputDialog">InputDialog Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />