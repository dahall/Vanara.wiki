# UAC.CanElevate Method 
 

Determines whether the provided process can be elevated. Effectively, this checks that UAC is available and that the process is running under an account that belongs to the Administrators group.

**Namespace:**&nbsp;<a href="N_Vanara_Security">Vanara.Security</a><br />**Assembly:**&nbsp;Vanara.Security (in Vanara.Security.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public static bool CanElevate(
	Process process = null
)
```

**VB**<br />
``` VB
Public Shared Function CanElevate ( 
	Optional process As Process = Nothing
) As Boolean
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Security/UAC.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>process (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ccf1tfx0" target="_blank">System.Diagnostics.Process</a><br />The process. If this value is `null`, then the current process is used.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if this process can be elevated; otherwise, `false`.

## See Also


#### Reference
<a href="T_Vanara_Security_UAC">UAC Class</a><br /><a href="N_Vanara_Security">Vanara.Security Namespace</a><br />