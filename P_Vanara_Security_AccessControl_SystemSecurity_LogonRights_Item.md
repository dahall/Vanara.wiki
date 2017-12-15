# SystemSecurity.LogonRights.Item Property 
 

Gets or sets the enablement of the specified privilege.

**Namespace:**&nbsp;<a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl</a><br />**Assembly:**&nbsp;Vanara.Security (in Vanara.Security.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public bool this[
	SystemSecurity.AccountLogonRights right
] { get; set; }
```

**VB**<br />
``` VB
Public Default Property Item ( 
	right As SystemSecurity.AccountLogonRights
) As Boolean
	Get
	Set
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Security/AccessControl/SystemSecurity.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>right</dt><dd>Type: <a href="T_Vanara_Security_AccessControl_SystemSecurity_AccountLogonRights">Vanara.Security.AccessControl.SystemSecurity.AccountLogonRights</a><br />The name of the privilege.</dd></dl>

#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the specified privilege is enabled; otherwise `false`.

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />A value that represents the enablement of the specified privilege.

## See Also


#### Reference
<a href="T_Vanara_Security_AccessControl_SystemSecurity_LogonRights">SystemSecurity.LogonRights Class</a><br /><a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl Namespace</a><br />