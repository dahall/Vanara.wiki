# CredentialsDialog.ValidatePassword Event
 

Occurs after the OK button has been clicked for validation of the supplied credentials.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public event EventHandler<CredentialsDialog.PasswordValidatorEventArgs> ValidatePassword
```

**VB**<br />
``` VB
Public Event ValidatePassword As EventHandler(Of CredentialsDialog.PasswordValidatorEventArgs)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Dialogs/CredentialsDialog/CredentialsDialog.cs" title="View the source code">View Source</a><br />

#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_Vanara_Windows_Forms_CredentialsDialog_PasswordValidatorEventArgs">CredentialsDialog.PasswordValidatorEventArgs</a>)

## Remarks
If handled, the <a href="P_Vanara_Windows_Forms_CredentialsDialog_PasswordValidatorEventArgs_Validated">Validated</a> property must be set to `true` if the password is valid or `false` if not. If `false`, the <a href="http://msdn2.microsoft.com/en-us/library/e61ft40c" target="_blank">ShowDialog()</a> method will return <a href="http://msdn2.microsoft.com/en-us/library/5ahe29t9" target="_blank">Cancel</a>.

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_CredentialsDialog">CredentialsDialog Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />