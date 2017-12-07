# SystemSecurity.UserLogonRights Method 
 

Gets the system access for the specified user.

**Namespace:**&nbsp;<a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl</a><br />**Assembly:**&nbsp;Vanara.Security (in Vanara.Security.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public SystemSecurity.LogonRights UserLogonRights(
	string user
)
```

**VB**<br />
``` VB
Public Function UserLogonRights ( 
	user As String
) As SystemSecurity.LogonRights
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Security/AccessControl/SystemSecurity.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>user</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The user name of the account for which to manage privileges.</dd></dl>

#### Return Value
Type: <a href="T_Vanara_Security_AccessControl_SystemSecurity_LogonRights">SystemSecurity.LogonRights</a><br />A <a href="T_Vanara_Security_AccessControl_SystemSecurity_LogonRights">SystemSecurity.LogonRights</a> instance for the specified user.

## See Also


#### Reference
<a href="T_Vanara_Security_AccessControl_SystemSecurity">SystemSecurity Class</a><br /><a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl Namespace</a><br />