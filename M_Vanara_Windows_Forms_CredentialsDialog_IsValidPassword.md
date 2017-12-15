# CredentialsDialog.IsValidPassword Method 
 

Validates a password using the LogonUser API function.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static bool IsValidPassword(
	string userName,
	string password
)
```

**VB**<br />
``` VB
Public Shared Function IsValidPassword ( 
	userName As String,
	password As String
) As Boolean
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Dialogs/CredentialsDialog/CredentialsDialog.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>userName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the user.</dd><dt>password</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The password.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the credentials are validated, otherwise `false`.

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_CredentialsDialog">CredentialsDialog Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />