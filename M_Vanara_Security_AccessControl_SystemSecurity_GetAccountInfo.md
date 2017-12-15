# SystemSecurity.GetAccountInfo Method (Boolean, Boolean, SecurityIdentifier[])
 

Looks up a list of account names and returns information about each in a <a href="T_Vanara_Security_AccessControl_SystemSecurity_SystemAccountInfo">SystemSecurity.SystemAccountInfo</a> class. Requires the <a href="T_Vanara_Security_AccessControl_SystemSecurity_DesiredAccess">LookupNames</a> right.

**Namespace:**&nbsp;<a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl</a><br />**Assembly:**&nbsp;Vanara.Security (in Vanara.Security.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public IList<SystemSecurity.SystemAccountInfo> GetAccountInfo(
	bool preferInternetNames,
	bool disallowConnectedAccts,
	params SecurityIdentifier[] sids
)
```

**VB**<br />
``` VB
Public Function GetAccountInfo ( 
	preferInternetNames As Boolean,
	disallowConnectedAccts As Boolean,
	ParamArray sids As SecurityIdentifier()
) As IList(Of SystemSecurity.SystemAccountInfo)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Security/AccessControl/SystemSecurity.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>preferInternetNames</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />\[Missing <param name="preferInternetNames"/> documentation for "M:Vanara.Security.AccessControl.SystemSecurity.GetAccountInfo(System.Boolean,System.Boolean,System.Security.Principal.SecurityIdentifier[])"\]</dd><dt>disallowConnectedAccts</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />\[Missing <param name="disallowConnectedAccts"/> documentation for "M:Vanara.Security.AccessControl.SystemSecurity.GetAccountInfo(System.Boolean,System.Boolean,System.Security.Principal.SecurityIdentifier[])"\]</dd><dt>sids</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s0wwwkby" target="_blank">System.Security.Principal.SecurityIdentifier</a>[]<br />\[Missing <param name="sids"/> documentation for "M:Vanara.Security.AccessControl.SystemSecurity.GetAccountInfo(System.Boolean,System.Boolean,System.Security.Principal.SecurityIdentifier[])"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(<a href="T_Vanara_Security_AccessControl_SystemSecurity_SystemAccountInfo">SystemSecurity.SystemAccountInfo</a>)<br />Contains a corresponding result for each name provided in *sids*.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>At least one user name must be supplied.</td></tr></table>

## See Also


#### Reference
<a href="T_Vanara_Security_AccessControl_SystemSecurity">SystemSecurity Class</a><br /><a href="Overload_Vanara_Security_AccessControl_SystemSecurity_GetAccountInfo">GetAccountInfo Overload</a><br /><a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl Namespace</a><br />