# AccessControlEditorDialog Class
 

Displays a property sheet that contains a basic security property page. This property page enables the user to view and edit the access rights allowed or denied by the ACEs in an object's DACL.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">System.ComponentModel.Component</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/54yt69tx" target="_blank">System.Windows.Forms.CommonDialog</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Vanara.Windows.Forms.AccessControlEditorDialog<br />
**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public class AccessControlEditorDialog : CommonDialog
```

**VB**<br />
``` VB
Public Class AccessControlEditorDialog
	Inherits CommonDialog
```

The AccessControlEditorDialog type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Forms_AccessControlEditorDialog__ctor">AccessControlEditorDialog</a></td><td>
Initializes a new instance of the AccessControlEditorDialog class.</td></tr></table>&nbsp;
<a href="#accesscontroleditordialog-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_AllowDaclInheritanceReset">AllowDaclInheritanceReset</a></td><td>
When set, this flag displays the Reset permissions on all child objects and enable propagation of inheritable permissions check box in the Permissions page of the Access Control Settings window. This function does not reset the permissions and enable propagation of inheritable permissions.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_AllowEditAudit">AllowEditAudit</a></td><td>
If this flag is set and the user clicks the Advanced button, the system displays an advanced security property sheet that includes an Auditing property page for editing the object's SACL.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_AllowEditOwner">AllowEditOwner</a></td><td>
If this flag is set and the user clicks the Advanced button, the system displays an advanced security property sheet that includes an Owner property page for changing the object's owner.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_AllowSaclInheritanceReset">AllowSaclInheritanceReset</a></td><td>
When set, this flag displays the Reset auditing entries on all child objects and enables propagation of the inheritable auditing entries check box in the Auditing page of the Access Control Settings window. This function does not reset the permissions and enable propagation of inheritable permissions.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_AuditElevationRequired">AuditElevationRequired</a></td><td>
When set, this flag displays a shield on the Edit button of the advanced Auditing pages.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/w2kf6w79" target="_blank">CanRaiseEvents</a></td><td>
Gets a value indicating whether the component can raise an event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3c1xtx35" target="_blank">Container</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/z7xdfy67" target="_blank">IContainer</a> that contains the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_CustomPageTitle">CustomPageTitle</a></td><td>
If this flag is set, the Title property value is used as the title of the basic security property page. Otherwise, a default title is used.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c58hb4bw" target="_blank">DesignMode</a></td><td>
Gets a value that indicates whether the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> is currently in design mode.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_DisallowInheritance">DisallowInheritance</a></td><td>
If this flag is set, the access control editor hides the check box that controls the NO_PROPAGATE_INHERIT_ACE flag. This flag is relevant only when the Advanced flag is also set.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_DisallowProtectedAcls">DisallowProtectedAcls</a></td><td>
If this flag is set, the access control editor hides the check box that allows inheritable ACEs to propagate from the parent object to this object. If this flag is not set, the check box is visible. The check box is clear if the SE_DACL_PROTECTED flag is set in the object's security descriptor. In this case, the object's DACL is protected from being modified by inheritable ACEs. If the user clears the check box, any inherited ACEs in the security descriptor are deleted or converted to non-inherited ACEs. Before proceeding with this conversion, the system displays a warning message box to confirm the change.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_EditProperties">EditProperties</a></td><td>
If this flag is set, the system enables controls for editing ACEs that apply to the object's property sets and properties. These controls are available only on the property sheet displayed when the user clicks the Advanced button.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_ElevationRequired">ElevationRequired</a></td><td>
When set, this flag displays a shield on the Edit button of the simple and advanced Permissions pages.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/xe4ht2sc" target="_blank">Events</a></td><td>
Gets the list of event handlers that are attached to this <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_Flags">Flags</a></td><td>
Gets or sets the flags.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_HideSpecialPermissionTab">HideSpecialPermissionTab</a></td><td>
If this flag is set, the access control editor hides the Special Permissions tab on the Advanced Security Settings page.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_MayWrite">MayWrite</a></td><td>
Indicates that the access control editor cannot read the DACL but might be able to write to the DACL.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_ObjectGuid">ObjectGuid</a></td><td>
When set, indicates that the ObjectGuid property is valid. This is set in comparisons with object-specific ACEs in determining whether the ACE applies to the current object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_ObjectIsContainer">ObjectIsContainer</a></td><td>
Indicates that the object is a container. If this flag is set, the access control editor enables the controls relevant to the inheritance of permissions onto child objects.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_ObjectName">ObjectName</a></td><td>
Gets or sets the name of the object. If the <a href="M_Vanara_Windows_Forms_AccessControlEditorDialog_Initialize">Initialize(Object)</a> method is used, it will overwrite this value. If not, then the control will attempt to get the security information for this object based on the type specified by <a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_ResourceType">ResourceType</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_OwnerElevationRequired">OwnerElevationRequired</a></td><td>
When set, this flag displays a shield on the Edit button of the advanced Owner page.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_OwnerReadOnly">OwnerReadOnly</a></td><td>
If this flag is set, the user cannot change the owner of the object. Set this flag if EditOwner is set but the user does not have permission to change the owner.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_OwnerRecurse">OwnerRecurse</a></td><td>
Combine this flag with Container to display a check box on the owner page that indicates whether the user intends the new owner to be applied to all child objects as well as the current object. The access control editor does not perform the recursion.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_PageType">PageType</a></td><td>
Gets or sets the type of the page to display.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_ReadOnly">ReadOnly</a></td><td>
If this flag is set, the editor displays the object's security information, but the controls for editing the information are disabled. This flag cannot be combined with the ViewOnly flag.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_ResourceType">ResourceType</a></td><td>
Gets or sets the resource type of the object. If the <a href="M_Vanara_Windows_Forms_AccessControlEditorDialog_Initialize">Initialize(Object)</a> method is used, it will overwrite this value. If not, then the control will attempt to get the security information for this object based on the type specified by <a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_ObjectName">ObjectName</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_Result">Result</a></td><td>
Gets the resulting Security Descriptor.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_Sddl">Sddl</a></td><td>
Gets the resulting Security Descriptor in SDDL form.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_ServerIsDC">ServerIsDC</a></td><td>
Set this flag if the computer defined by the ServerName property is known to be a domain controller. If this flag is set, the domain name is included in the scope list of the Add Users and Groups dialog box. Otherwise, the pszServerName computer is used to determine the scope list of the dialog box.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_ServerName">ServerName</a></td><td>
Gets or sets the name of the server on which the object resides. A `null` value indicates the local machine.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_ShowAdvancedButton">ShowAdvancedButton</a></td><td>
Determines if the Advanced button is displayed on the basic security property page. If the user clicks this button, the system displays an advanced security property sheet that enables advanced editing of the discretionary access control list (DACL) of the object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_ShowAuditingResetButton">ShowAuditingResetButton</a></td><td>
When set, this flag displays the Reset Defaults button on the Auditing page.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_ShowDefaultButton">ShowDefaultButton</a></td><td>
If this flag is set, the Default button is displayed. If the user clicks this button, the access control editor calls the IAccessControlEditorDialogProvider.DefaultSecurity to retrieve an application-defined default security descriptor. The access control editor uses this security descriptor to reinitialize the property sheet, and the user is allowed to apply the change or cancel.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_ShowEffectivePermissionsPage">ShowEffectivePermissionsPage</a></td><td>
If this flag is set, the Effective Permissions page is displayed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_ShowOwnerResetButton">ShowOwnerResetButton</a></td><td>
When set, this flag displays the Reset Defaults button on the Owner page.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_ShowPermissionsResetButton">ShowPermissionsResetButton</a></td><td>
When set, this flag displays the Reset Defaults button on the Permissions page.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/1fycyexx" target="_blank">Site</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/bafktt51" target="_blank">ISite</a> of the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_TabTitle">TabTitle</a></td><td>
Gets or sets the title of the property page tab. If this value is not set, a default will be used.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/49es466b" target="_blank">Tag</a></td><td>
Gets or sets an object that contains data about the control.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/54yt69tx" target="_blank">CommonDialog</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_ViewOnly">ViewOnly</a></td><td>
If this flag is set, the editor displays the object's security information, but the controls for editing the information are disabled. This flag cannot be combined with the EditOnly flag.</td></tr></table>&nbsp;
<a href="#accesscontroleditordialog-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2ch65xad" target="_blank">CreateObjRef</a></td><td>
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3cc9y48w" target="_blank">Dispose()</a></td><td>
Releases all resources used by the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/d9yzd5cx" target="_blank">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> and optionally releases the managed resources.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/az5741fh" target="_blank">Finalize</a></td><td>
Releases unmanaged resources and performs other cleanup operations before the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c6y7316f" target="_blank">GetLifetimeService</a></td><td>
Retrieves the current lifetime service object that controls the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/6szz9afc" target="_blank">GetService</a></td><td>
Returns an object that represents a service provided by the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> or by its <a href="http://msdn2.microsoft.com/en-us/library/bxa2xz9d" target="_blank">Container</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/db6d96tw" target="_blank">HookProc</a></td><td>
Defines the common dialog box hook procedure that is overridden to add specific functionality to a common dialog box.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/54yt69tx" target="_blank">CommonDialog</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Forms_AccessControlEditorDialog_Initialize">Initialize(Object)</a></td><td>
Initializes the dialog with the specified known object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Forms_AccessControlEditorDialog_Initialize_1">Initialize(CommonObjectSecurity, String, String)</a></td><td>
Initializes the dialog with the specified <a href="http://msdn2.microsoft.com/en-us/library/2z9wa9db" target="_blank">CommonObjectSecurity</a> value and names.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Forms_AccessControlEditorDialog_Initialize_4">Initialize(String, String, ResourceType)</a></td><td>
Initializes the dialog with the specified known object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Forms_AccessControlEditorDialog_Initialize_2">Initialize(String, String, Boolean, ResourceType, Byte[], String)</a></td><td>
Initializes the dialog with a known resource type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Forms_AccessControlEditorDialog_Initialize_3">Initialize(String, String, Boolean, IAccessControlEditorDialogProvider, Byte[], String)</a></td><td>
Initializes the dialog with a custom provider.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zwt5tzck" target="_blank">InitializeLifetimeService</a></td><td>
Obtains a lifetime service object to control the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone()</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131262" target="_blank">MemberwiseClone(Boolean)</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/340d36tx" target="_blank">OnHelpRequest</a></td><td>
Raises the <a href="http://msdn2.microsoft.com/en-us/library/90c7cfk5" target="_blank">HelpRequest</a> event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/54yt69tx" target="_blank">CommonDialog</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/kb15d4bz" target="_blank">OwnerWndProc</a></td><td>
Defines the owner window procedure that is overridden to add specific functionality to a common dialog box.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/54yt69tx" target="_blank">CommonDialog</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Forms_AccessControlEditorDialog_Reset">Reset</a></td><td>
When overridden in a derived class, resets the properties of a common dialog box to their default values.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2ysca6ae" target="_blank">CommonDialog.Reset()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Vanara_Windows_Forms_AccessControlEditorDialog_RunDialog">RunDialog</a></td><td>
Runs the dialog.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/w86174ak" target="_blank">CommonDialog.RunDialog(IntPtr)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/e61ft40c" target="_blank">ShowDialog()</a></td><td>
Runs a common dialog box with a default owner.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/54yt69tx" target="_blank">CommonDialog</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/9a55b9ds" target="_blank">ShowDialog(IWin32Window)</a></td><td>
Runs a common dialog box with the specified owner.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/54yt69tx" target="_blank">CommonDialog</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/z819d1t5" target="_blank">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> containing the name of the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>, if any. This method should not be overridden.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr></table>&nbsp;
<a href="#accesscontroleditordialog-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/adz0f023" target="_blank">Disposed</a></td><td>
Occurs when the component is disposed by a call to the <a href="http://msdn2.microsoft.com/en-us/library/3cc9y48w" target="_blank">Dispose()</a> method.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/90c7cfk5" target="_blank">HelpRequest</a></td><td>
Occurs when the user clicks the Help button on a common dialog box.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/54yt69tx" target="_blank">CommonDialog</a>.)</td></tr></table>&nbsp;
<a href="#accesscontroleditordialog-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Vanara_Windows_Forms_AccessControlEditorDialog_taskResourceType">taskResourceType</a></td><td>
Pseudo type cast for a Task specific ResourceType.</td></tr></table>&nbsp;
<a href="#accesscontroleditordialog-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_GetPropertyValue__1">GetPropertyValue(T)</a></td><td>
Gets a named property value from an object.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_InvokeMethod">InvokeMethod(String, Object[])</a></td><td>Overloaded.  
Invokes a named method on an object with parameters and no return value.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_InvokeMethod_1">InvokeMethod(String, Type[], Object[])</a></td><td>Overloaded.  
Invokes a named method on an object with parameters and no return value.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_InvokeMethod__1">InvokeMethod(T)(String, Object[])</a></td><td>Overloaded.  
Invokes a named method on an object with parameters and no return value.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_InvokeMethod__1_1">InvokeMethod(T)(String, Type[], Object[])</a></td><td>Overloaded.  
Invokes a named method on an object with parameters and no return value.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr></table>&nbsp;
<a href="#accesscontroleditordialog-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />