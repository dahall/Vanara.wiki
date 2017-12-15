# SystemSecurity.GetAccountInfo Method (String)
 

Looks up an account name and returns information about it in a <a href="T_Vanara_Security_AccessControl_SystemSecurity_SystemAccountInfo">SystemSecurity.SystemAccountInfo</a> class. Requires the <a href="T_Vanara_Security_AccessControl_SystemSecurity_DesiredAccess">LookupNames</a> right.

**Namespace:**&nbsp;<a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl</a><br />**Assembly:**&nbsp;Vanara.Security (in Vanara.Security.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public SystemSecurity.SystemAccountInfo GetAccountInfo(
	string name
)
```

**VB**<br />
``` VB
Public Function GetAccountInfo ( 
	name As String
) As SystemSecurity.SystemAccountInfo
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Security/AccessControl/SystemSecurity.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the account. This string can be the name of a user, group, or local group account, or the name of a domain. Domain names can be DNS domain names or NetBIOS domain names.</dd></dl>

#### Return Value
Type: <a href="T_Vanara_Security_AccessControl_SystemSecurity_SystemAccountInfo">SystemSecurity.SystemAccountInfo</a><br />A <a href="T_Vanara_Security_AccessControl_SystemSecurity_SystemAccountInfo">SystemSecurity.SystemAccountInfo</a> for the *name*.

## See Also


#### Reference
<a href="T_Vanara_Security_AccessControl_SystemSecurity">SystemSecurity Class</a><br /><a href="Overload_Vanara_Security_AccessControl_SystemSecurity_GetAccountInfo">GetAccountInfo Overload</a><br /><a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl Namespace</a><br />