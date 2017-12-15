# SystemSecurity.AccountPrivileges.Item Property (String)
 

Gets or sets the enablement of the specified privilege.

**Namespace:**&nbsp;<a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl</a><br />**Assembly:**&nbsp;Vanara.Security (in Vanara.Security.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public bool this[
	string privilege
] { get; set; }
```

**VB**<br />
``` VB
Public Default Property Item ( 
	privilege As String
) As Boolean
	Get
	Set
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Security/AccessControl/SystemSecurity.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>privilege</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the privilege.</dd></dl>

#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the specified privilege is enabled; otherwise `false`.

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />A value that represents the enablement of the specified privilege.

## See Also


#### Reference
<a href="T_Vanara_Security_AccessControl_SystemSecurity_AccountPrivileges">SystemSecurity.AccountPrivileges Class</a><br /><a href="Overload_Vanara_Security_AccessControl_SystemSecurity_AccountPrivileges_Item">Item Overload</a><br /><a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl Namespace</a><br />