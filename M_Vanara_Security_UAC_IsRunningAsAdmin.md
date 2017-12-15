# UAC.IsRunningAsAdmin Method 
 

The function checks whether the primary access token of the process belongs to user account that is a member of the local Administrators group, even if it currently is not elevated.

**Namespace:**&nbsp;<a href="N_Vanara_Security">Vanara.Security</a><br />**Assembly:**&nbsp;Vanara.Security (in Vanara.Security.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static bool IsRunningAsAdmin(
	Process proc = null
)
```

**VB**<br />
``` VB
Public Shared Function IsRunningAsAdmin ( 
	Optional proc As Process = Nothing
) As Boolean
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Security/UAC.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>proc (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ccf1tfx0" target="_blank">System.Diagnostics.Process</a><br />The process to check.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />Returns true if the primary access token of the process belongs to user account that is a member of the local Administrators group. Returns false if the token does not.

## See Also


#### Reference
<a href="T_Vanara_Security_UAC">UAC Class</a><br /><a href="N_Vanara_Security">Vanara.Security Namespace</a><br />