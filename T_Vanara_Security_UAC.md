# UAC Class
 

Provides information about the state of User Access Control for the system.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Vanara.Security.UAC<br />
**Namespace:**&nbsp;<a href="N_Vanara_Security">Vanara.Security</a><br />**Assembly:**&nbsp;Vanara.Security (in Vanara.Security.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public static class UAC
```

**VB**<br />
``` VB
Public NotInheritable Class UAC
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Security/UAC.cs" title="View the source code">View Source</a><br />
The UAC type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Security_UAC_CanElevate">CanElevate</a></td><td>
Determines whether the provided process can be elevated. Effectively, this checks that UAC is available and that the process is running under an account that belongs to the Administrators group.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Security_UAC_IsElevated">IsElevated</a></td><td>
Determines whether the specified process is elevated.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Security_UAC_IsEnabled">IsEnabled</a></td><td>
Determines whether UAC is enabled on this system.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Security_UAC_IsRunningAsAdmin">IsRunningAsAdmin</a></td><td>
The function checks whether the primary access token of the process belongs to user account that is a member of the local Administrators group, even if it currently is not elevated.</td></tr></table>&nbsp;
<a href="#uac-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Vanara_Security">Vanara.Security Namespace</a><br />