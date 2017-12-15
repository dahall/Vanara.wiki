# IAccessControlEditorDialogProvider.GetEffectivePermission Method (AdvApi32.PSID, String, IntPtr)
 

Gets the effective permissions for the provided Sid within the Security Descriptor. Called only when no object type identifier is specified.

**Namespace:**&nbsp;<a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
uint[] GetEffectivePermission(
	PSID pUserSid,
	string serverName,
	IntPtr pSecurityDescriptor
)
```

**VB**<br />
``` VB
Function GetEffectivePermission ( 
	pUserSid As PSID,
	serverName As String,
	pSecurityDescriptor As IntPtr
) As UInteger()
```


#### Parameters
&nbsp;<dl><dt>pUserSid</dt><dd>Type: PSID<br />A pointer to the Sid of the identity to check.</dd><dt>serverName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the server. This can be `null`.</dd><dt>pSecurityDescriptor</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />A pointer to the security descriptor.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a>[]<br />An array of access masks.

## See Also


#### Reference
<a href="T_Vanara_Security_AccessControl_IAccessControlEditorDialogProvider">IAccessControlEditorDialogProvider Interface</a><br /><a href="Overload_Vanara_Security_AccessControl_IAccessControlEditorDialogProvider_GetEffectivePermission">GetEffectivePermission Overload</a><br /><a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl Namespace</a><br />