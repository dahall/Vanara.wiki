# SystemShutdown.ExitWindows Method 
 

Logs off the current user, shuts down the system, or shuts down and restarts the system. It sends the WM_QUERYENDSESSION message to all applications to determine if they can be terminated.

**Namespace:**&nbsp;<a href="N_Vanara_Diagnostics">Vanara.Diagnostics</a><br />**Assembly:**&nbsp;Vanara.SystemServices (in Vanara.SystemServices.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static bool ExitWindows(
	ExitWindowsFlags flags = ExitWindowsFlags.EWX_LOGOFF,
	SystemShutDownReason reason = SystemShutDownReason.SHTDN_REASON_MINOR_NONE
)
```

**VB**<br />
``` VB
Public Shared Function ExitWindows ( 
	Optional flags As ExitWindowsFlags = ExitWindowsFlags.EWX_LOGOFF,
	Optional reason As SystemShutDownReason = SystemShutDownReason.SHTDN_REASON_MINOR_NONE
) As Boolean
```

<a href="https://github.com/dahall/Vanara/blob/master/src/System/Diagnostics/SystemShutdown.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>flags (Optional)</dt><dd>Type: ExitWindowsFlags<br />Specifies the type of shutdown.</dd><dt>reason (Optional)</dt><dd>Type: <a href="T_Vanara_PInvoke_SystemShutDownReason">Vanara.PInvoke.SystemShutDownReason</a><br />The reason for initiating the shutdown.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />If the function succeeds, the return value is nonzero.<br /><br>If the function fails, the return value is zero. To get extended error information, call Marshal.GetLastWin32Error.</br>

## See Also


#### Reference
<a href="T_Vanara_Diagnostics_SystemShutdown">SystemShutdown Class</a><br /><a href="N_Vanara_Diagnostics">Vanara.Diagnostics Namespace</a><br />