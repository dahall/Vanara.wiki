# CredentialsDialog.ConfirmCredentials Method 
 

Confirms the credentials.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public bool ConfirmCredentials(
	bool updateCredentials
)
```

**VB**<br />
``` VB
Public Function ConfirmCredentials ( 
	updateCredentials As Boolean
) As Boolean
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Dialogs/CredentialsDialog/CredentialsDialog.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>updateCredentials</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If set to `true` the credentials are stored in the credential manager.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the credentials were confirmed; otherwise `false`.

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_CredentialsDialog">CredentialsDialog Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />