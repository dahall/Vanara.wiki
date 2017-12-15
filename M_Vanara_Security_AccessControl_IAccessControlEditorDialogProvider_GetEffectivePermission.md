# IAccessControlEditorDialogProvider.GetEffectivePermission Method (Guid, AdvApi32.PSID, String, IntPtr, OBJECT_TYPE_LIST[])
 

Gets the effective permissions for the provided Sid within the Security Descriptor. Called only when an object type identifier is specified.

**Namespace:**&nbsp;<a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
uint[] GetEffectivePermission(
	Guid objTypeId,
	PSID pUserSid,
	string serverName,
	IntPtr pSecurityDescriptor,
	out OBJECT_TYPE_LIST[] objectTypeList
)
```

**VB**<br />
``` VB
Function GetEffectivePermission ( 
	objTypeId As Guid,
	pUserSid As PSID,
	serverName As String,
	pSecurityDescriptor As IntPtr,
	<OutAttribute> ByRef objectTypeList As OBJECT_TYPE_LIST()
) As UInteger()
```


#### Parameters
&nbsp;<dl><dt>objTypeId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />The object type identifier.</dd><dt>pUserSid</dt><dd>Type: PSID<br />A pointer to the Sid of the identity to check.</dd><dt>serverName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the server. This can be `null`.</dd><dt>pSecurityDescriptor</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />A pointer to the security descriptor.</dd><dt>objectTypeList</dt><dd>Type: <a href="T_Vanara_PInvoke_OBJECT_TYPE_LIST">Vanara.PInvoke.OBJECT_TYPE_LIST</a>[]<br />The object type list.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a>[]<br />An array of access masks.

## See Also


#### Reference
<a href="T_Vanara_Security_AccessControl_IAccessControlEditorDialogProvider">IAccessControlEditorDialogProvider Interface</a><br /><a href="Overload_Vanara_Security_AccessControl_IAccessControlEditorDialogProvider_GetEffectivePermission">GetEffectivePermission Overload</a><br /><a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl Namespace</a><br />