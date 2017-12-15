# SystemShutdown.AbortShutdown Method 
 

Stops a system shutdown started by using the InitiateSystemShutdown function.

**Namespace:**&nbsp;<a href="N_Vanara_Diagnostics">Vanara.Diagnostics</a><br />**Assembly:**&nbsp;Vanara.SystemServices (in Vanara.SystemServices.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static bool AbortShutdown(
	string machineName = null
)
```

**VB**<br />
``` VB
Public Shared Function AbortShutdown ( 
	Optional machineName As String = Nothing
) As Boolean
```

<a href="https://github.com/dahall/Vanara/blob/master/src/System/Diagnostics/SystemShutdown.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>machineName (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />String that specifies the network name of the computer where the shutdown is to be stopped. If NULL or an empty string, the function stops the shutdown on the local computer.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />0 on failure, non-zero for success

## See Also


#### Reference
<a href="T_Vanara_Diagnostics_SystemShutdown">SystemShutdown Class</a><br /><a href="N_Vanara_Diagnostics">Vanara.Diagnostics Namespace</a><br />