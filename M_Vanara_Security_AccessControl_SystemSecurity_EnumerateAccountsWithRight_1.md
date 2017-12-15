# SystemSecurity.EnumerateAccountsWithRight Method (SystemPrivilege)
 

Enumerates the accounts with the specified privilege. Requires the <a href="T_Vanara_Security_AccessControl_SystemSecurity_DesiredAccess">LookupNames</a> and <a href="T_Vanara_Security_AccessControl_SystemSecurity_DesiredAccess">ViewLocalInformation</a> rights.

**Namespace:**&nbsp;<a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl</a><br />**Assembly:**&nbsp;Vanara.Security (in Vanara.Security.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public IEnumerable<SecurityIdentifier> EnumerateAccountsWithRight(
	SystemPrivilege privilege
)
```

**VB**<br />
``` VB
Public Function EnumerateAccountsWithRight ( 
	privilege As SystemPrivilege
) As IEnumerable(Of SecurityIdentifier)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Security/AccessControl/SystemSecurity.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>privilege</dt><dd>Type: <a href="T_Vanara_Security_AccessControl_SystemPrivilege">Vanara.Security.AccessControl.SystemPrivilege</a><br />The privilege.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/s0wwwkby" target="_blank">SecurityIdentifier</a>)<br />An array of <a href="http://msdn2.microsoft.com/en-us/library/s0wwwkby" target="_blank">SecurityIdentifier</a> objects representing all accounts with the specified privilege.

## See Also


#### Reference
<a href="T_Vanara_Security_AccessControl_SystemSecurity">SystemSecurity Class</a><br /><a href="Overload_Vanara_Security_AccessControl_SystemSecurity_EnumerateAccountsWithRight">EnumerateAccountsWithRight Overload</a><br /><a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl Namespace</a><br />