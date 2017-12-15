# SECURITY_ATTRIBUTES.lpSecurityDescriptor Field
 

A pointer to a SECURITY_DESCRIPTOR structure that controls access to the object. If the value of this member is NULL, the object is assigned the default security descriptor associated with the access token of the calling process. This is not the same as granting access to everyone by assigning a NULL discretionary access control list (DACL). By default, the default DACL in the access token of a process allows access only to the user represented by the access token.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public IntPtr lpSecurityDescriptor
```

**VB**<br />
``` VB
Public lpSecurityDescriptor As IntPtr
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinBase/SECURITY_ATTRIBUTES.cs" title="View the source code">View Source</a><br />

#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>

## See Also


#### Reference
<a href="T_Vanara_PInvoke_SECURITY_ATTRIBUTES">SECURITY_ATTRIBUTES Class</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />