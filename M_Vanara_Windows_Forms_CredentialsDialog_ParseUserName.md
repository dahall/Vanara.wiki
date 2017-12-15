# CredentialsDialog.ParseUserName Method 
 

Wraps the CredUIParseUserName function which extracts the domain and user account name from a fully qualified user name.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static void ParseUserName(
	string userName,
	out string user,
	out string domain
)
```

**VB**<br />
``` VB
Public Shared Sub ParseUserName ( 
	userName As String,
	<OutAttribute> ByRef user As String,
	<OutAttribute> ByRef domain As String
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Dialogs/CredentialsDialog/CredentialsDialog.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>userName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Contains the user name to be parsed. The name must be in UPN or down-level format, or a certificate.</dd><dt>user</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Receives the user account name.</dd><dt>domain</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Receives the domain name. If *userName* specifies a certificate, domain will be NULL.</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_CredentialsDialog">CredentialsDialog Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />