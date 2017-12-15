# PrivilegedCodeBlock Constructor (Process, SystemPrivilege[])
 

Initializes a new instance of the <a href="T_Vanara_Security_AccessControl_PrivilegedCodeBlock">PrivilegedCodeBlock</a> class.

**Namespace:**&nbsp;<a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl</a><br />**Assembly:**&nbsp;Vanara.Security (in Vanara.Security.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public PrivilegedCodeBlock(
	Process process,
	params SystemPrivilege[] systemPrivileges
)
```

**VB**<br />
``` VB
Public Sub New ( 
	process As Process,
	ParamArray systemPrivileges As SystemPrivilege()
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Security/AccessControl/PrivilegedCodeBlock.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>process</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ccf1tfx0" target="_blank">System.Diagnostics.Process</a><br />Process on which to enable the <a href="T_Vanara_Security_AccessControl_SystemPrivilege">SystemPrivilege</a>.</dd><dt>systemPrivileges</dt><dd>Type: <a href="T_Vanara_Security_AccessControl_SystemPrivilege">Vanara.Security.AccessControl.SystemPrivilege</a>[]<br />The privileges.</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_Security_AccessControl_PrivilegedCodeBlock">PrivilegedCodeBlock Class</a><br /><a href="Overload_Vanara_Security_AccessControl_PrivilegedCodeBlock__ctor">PrivilegedCodeBlock Overload</a><br /><a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl Namespace</a><br />