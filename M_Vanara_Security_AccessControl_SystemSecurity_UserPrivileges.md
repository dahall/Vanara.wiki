# SystemSecurity.UserPrivileges Method 
 

Gets the account rights for the specified user.

**Namespace:**&nbsp;<a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl</a><br />**Assembly:**&nbsp;Vanara.Security (in Vanara.Security.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public SystemSecurity.AccountPrivileges UserPrivileges(
	string user
)
```

**VB**<br />
``` VB
Public Function UserPrivileges ( 
	user As String
) As SystemSecurity.AccountPrivileges
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Security/AccessControl/SystemSecurity.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>user</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The user name of the account for which to manage privileges.</dd></dl>

#### Return Value
Type: <a href="T_Vanara_Security_AccessControl_SystemSecurity_AccountPrivileges">SystemSecurity.AccountPrivileges</a><br />A <a href="T_Vanara_Security_AccessControl_SystemSecurity_AccountPrivileges">SystemSecurity.AccountPrivileges</a> instance for the specified user.

## See Also


#### Reference
<a href="T_Vanara_Security_AccessControl_SystemSecurity">SystemSecurity Class</a><br /><a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl Namespace</a><br />