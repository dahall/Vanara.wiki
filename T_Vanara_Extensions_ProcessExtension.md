# ProcessExtension Class
 

\[Missing <summary> documentation for "T:Vanara.Extensions.ProcessExtension"\]


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Vanara.Extensions.ProcessExtension<br />
**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.SystemServices (in Vanara.SystemServices.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static class ProcessExtension
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public NotInheritable Class ProcessExtension
```

<a href="https://github.com/dahall/Vanara/blob/master/src/System/Extensions/ProcessExtension.cs" title="View the source code">View Source</a><br />
The ProcessExtension type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_ProcessExtension_DisablePrivilege">DisablePrivilege</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_ProcessExtension_EnablePrivilege">EnablePrivilege</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_ProcessExtension_GetChildProcesses">GetChildProcesses</a></td><td>
Gets the child processes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_ProcessExtension_GetIntegrityLevel">GetIntegrityLevel</a></td><td>
The function gets the integrity level of the current process. Integrity level is only available on Windows Vista and newer operating systems, thus GetProcessIntegrityLevel throws an exception if it is called on systems prior to Windows Vista.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_ProcessExtension_GetParentProcess">GetParentProcess</a></td><td>
Gets the parent process.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_ProcessExtension_GetPrivileges">GetPrivileges</a></td><td>
Gets the privileges for this process.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_ProcessExtension_HasPrivilege">HasPrivilege</a></td><td>
Determines whether the specified privilege is had by the process.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_ProcessExtension_HasPrivileges">HasPrivileges</a></td><td>
Determines whether the specified privileges are had by the process.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_ProcessExtension_IsElevated">IsElevated</a></td><td>
The function gets the elevation information of the current process. It dictates whether the process is elevated or not. Token elevation is only available on Windows Vista and newer operating systems, thus IsProcessElevated throws a C++ exception if it is called on systems prior to Windows Vista. It is not appropriate to use this function to determine whether a process is run as administrator.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_ProcessExtension_IsRunningAsAdmin">IsRunningAsAdmin</a></td><td>
The function checks whether the primary access token of the process belongs to user account that is a member of the local Administrators group, even if it currently is not elevated.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_ProcessExtension_RemovePrivilege">RemovePrivilege</a></td><td /></tr></table>&nbsp;
<a href="#processextension-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />