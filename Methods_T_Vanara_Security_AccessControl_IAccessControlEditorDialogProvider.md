# IAccessControlEditorDialogProvider Methods
 

The <a href="T_Vanara_Security_AccessControl_IAccessControlEditorDialogProvider">IAccessControlEditorDialogProvider</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Security_AccessControl_IAccessControlEditorDialogProvider_GetAccessListInfo">GetAccessListInfo</a></td><td>
Gets an array of SI_ACCESS structures which define how to display different access rights supplied to the editor along with the index of the access right that should be applied to new ACEs.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Security_AccessControl_IAccessControlEditorDialogProvider_GetDefaultSecurity">GetDefaultSecurity</a></td><td>
Gets a default Security Descriptor for resetting the security of the object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Security_AccessControl_IAccessControlEditorDialogProvider_GetEffectivePermission_1">GetEffectivePermission(PSID, String, IntPtr)</a></td><td>
Gets the effective permissions for the provided Sid within the Security Descriptor. Called only when no object type identifier is specified.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Security_AccessControl_IAccessControlEditorDialogProvider_GetEffectivePermission">GetEffectivePermission(Guid, PSID, String, IntPtr, OBJECT_TYPE_LIST[])</a></td><td>
Gets the effective permissions for the provided Sid within the Security Descriptor. Called only when an object type identifier is specified.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Security_AccessControl_IAccessControlEditorDialogProvider_GetGenericMapping">GetGenericMapping</a></td><td>
Gets the generic mapping for standard rights.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Security_AccessControl_IAccessControlEditorDialogProvider_GetInheritSource">GetInheritSource</a></td><td>
Determines the source of inherited access control entries (ACEs) in discretionary access control lists (DACLs) and system access control lists (SACLs).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Security_AccessControl_IAccessControlEditorDialogProvider_GetInheritTypes">GetInheritTypes</a></td><td>
Gets inheritance information for supported object type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Security_AccessControl_IAccessControlEditorDialogProvider_PropertySheetPageCallback">PropertySheetPageCallback</a></td><td>
Callback method for the property pages.</td></tr></table>&nbsp;
<a href="#iaccesscontroleditordialogprovider-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_Vanara_Security_AccessControl_IAccessControlEditorDialogProvider">IAccessControlEditorDialogProvider Interface</a><br /><a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl Namespace</a><br />