# Vanara.Security.AccessControl Namespace
 

Access control


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_Security_AccessControl_AccessControlHelper">AccessControlHelper</a></td><td /></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_Security_AccessControl_GenericProvider">GenericProvider</a></td><td>
Base implementation of <a href="T_Vanara_Security_AccessControl_IAccessControlEditorDialogProvider">IAccessControlEditorDialogProvider</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_Security_AccessControl_PinnedAcl">PinnedAcl</a></td><td /></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_Security_AccessControl_PinnedSid">PinnedSid</a></td><td /></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_Security_AccessControl_PrivilegeAndAttributes">PrivilegeAndAttributes</a></td><td /></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_Security_AccessControl_PrivilegedCodeBlock">PrivilegedCodeBlock</a></td><td>
Elevate user privileges for a code block similar to a `lock` or `using` statement.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_Security_AccessControl_PrivilegeExtension">PrivilegeExtension</a></td><td /></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_Security_AccessControl_SystemSecurity">SystemSecurity</a></td><td>
Provides access to the local security authority on a given server.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_Security_AccessControl_SystemSecurity_AccountPrivileges">SystemSecurity.AccountPrivileges</a></td><td>
Allows for the privileges of a user to be retrieved, enumerated and set.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_Security_AccessControl_SystemSecurity_LogonRights">SystemSecurity.LogonRights</a></td><td>
Allows for the privileges of a user to be retrieved, enumerated and set.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_Security_AccessControl_SystemSecurity_SystemAccountInfo">SystemSecurity.SystemAccountInfo</a></td><td>
Contains a corresponding result for each name provided to the <a href="M_Vanara_Security_AccessControl_SystemSecurity_GetAccountInfo_1">GetAccountInfo(Boolean, String[])</a> method.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_Vanara_Security_AccessControl_IAccessControlEditorDialogProvider">IAccessControlEditorDialogProvider</a></td><td>
An interface for defining an information provider for object types supplied to the <a href="T_Vanara_Windows_Forms_AccessControlEditorDialog">AccessControlEditorDialog</a>.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Vanara_Security_AccessControl_SystemPrivilege">SystemPrivilege</a></td><td>
Privilege determining the type of system operations that can be performed.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Vanara_Security_AccessControl_SystemSecurity_AccountLogonRights">SystemSecurity.AccountLogonRights</a></td><td>
Account rights determine the type of logon that a user account can perform. An administrator assigns account rights to user and group accounts. Each user's account rights include those granted to the user and to the groups to which the user belongs.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Vanara_Security_AccessControl_SystemSecurity_DesiredAccess">SystemSecurity.DesiredAccess</a></td><td>
Access rights for a local security policy.</td></tr></table>&nbsp;
