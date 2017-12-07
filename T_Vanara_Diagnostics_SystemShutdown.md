# SystemShutdown Class
 

\[Missing <summary> documentation for "T:Vanara.Diagnostics.SystemShutdown"\]


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Vanara.Diagnostics.SystemShutdown<br />
**Namespace:**&nbsp;<a href="N_Vanara_Diagnostics">Vanara.Diagnostics</a><br />**Assembly:**&nbsp;Vanara.UI (in Vanara.UI.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public static class SystemShutdown
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public NotInheritable Class SystemShutdown
```

<a href="https://github.com/dahall/Vanara/blob/master/src/UI/Diagnostics/SystemShutdown.cs" title="View the source code">View Source</a><br />
The SystemShutdown type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Diagnostics_SystemShutdown_AbortShutdown">AbortShutdown</a></td><td>
Stops a system shutdown started by using the InitiateSystemShutdown function.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Diagnostics_SystemShutdown_ExitWindows">ExitWindows</a></td><td>
Logs off the current user, shuts down the system, or shuts down and restarts the system. It sends the WM_QUERYENDSESSION message to all applications to determine if they can be terminated.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Diagnostics_SystemShutdown_InitiateShutdown_1">InitiateShutdown(String, String, TimeSpan, ShutdownFlags, SystemShutDownReason)</a></td><td>
Initiates a shutdown and restart of the specified computer, and restarts any applications that have been registered for restart.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Diagnostics_SystemShutdown_InitiateShutdown">InitiateShutdown(String, String, Nullable(TimeSpan), Boolean, Boolean, SystemShutDownReason)</a></td><td>
Initiates a shutdown and optional restart of the specified computer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Diagnostics_SystemShutdown_LockWorkStation">LockWorkStation</a></td><td>
Locks the workstation's display, protecting it from unauthorized use.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Diagnostics_SystemShutdown_ShutdownBlockReasonGet">ShutdownBlockReasonGet</a></td><td>
Retrieves the reason string set by the <a href="M_Vanara_Diagnostics_SystemShutdown_ShutdownBlockReasonSet">ShutdownBlockReasonSet(Form, String)</a> function.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Diagnostics_SystemShutdown_ShutdownBlockReasonRemove">ShutdownBlockReasonRemove</a></td><td>
Indicates that the system can be shut down and frees the reason string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Diagnostics_SystemShutdown_ShutdownBlockReasonSet">ShutdownBlockReasonSet</a></td><td>
Indicates that the system cannot be shut down and sets a reason string to be displayed to the user if system shutdown is initiated.</td></tr></table>&nbsp;
<a href="#systemshutdown-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Vanara_Diagnostics">Vanara.Diagnostics Namespace</a><br />