# SystemSecurity Constructor 
 

Initializes a new instance of the <a href="T_Vanara_Security_AccessControl_SystemSecurity">SystemSecurity</a> class.

**Namespace:**&nbsp;<a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl</a><br />**Assembly:**&nbsp;Vanara.Security (in Vanara.Security.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public SystemSecurity(
	SystemSecurity.DesiredAccess access = SystemSecurity.DesiredAccess.AllAccess,
	string server = null
)
```

**VB**<br />
``` VB
Public Sub New ( 
	Optional access As SystemSecurity.DesiredAccess = SystemSecurity.DesiredAccess.AllAccess,
	Optional server As String = Nothing
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Security/AccessControl/SystemSecurity.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>access (Optional)</dt><dd>Type: <a href="T_Vanara_Security_AccessControl_SystemSecurity_DesiredAccess">Vanara.Security.AccessControl.SystemSecurity.DesiredAccess</a><br />The access rights mask for the actions to be taken.</dd><dt>server (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The server. Use `null` for the local server.</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_Security_AccessControl_SystemSecurity">SystemSecurity Class</a><br /><a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl Namespace</a><br />