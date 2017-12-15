# GenericProvider.GetAccessListInfo Method 
 

Gets an array of SI_ACCESS structures which define how to display different access rights supplied to the editor along with the index of the access right that should be applied to new ACEs.

**Namespace:**&nbsp;<a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public virtual void GetAccessListInfo(
	SI_OBJECT_INFO_Flags flags,
	out SI_ACCESS[] rights,
	out uint defaultIndex
)
```

**VB**<br />
``` VB
Public Overridable Sub GetAccessListInfo ( 
	flags As SI_OBJECT_INFO_Flags,
	<OutAttribute> ByRef rights As SI_ACCESS(),
	<OutAttribute> ByRef defaultIndex As UInteger
)
```


#### Parameters
&nbsp;<dl><dt>flags</dt><dd>Type: SI_OBJECT_INFO_Flags<br />A set of bit flags that indicate the property page being initialized. This value is zero if the basic security page is being initialized.</dd><dt>rights</dt><dd>Type: SI_ACCESS[]<br />The access right information for each right.</dd><dt>defaultIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The default index in the *rights* array for new ACEs.</dd></dl>

#### Implements
<a href="M_Vanara_Security_AccessControl_IAccessControlEditorDialogProvider_GetAccessListInfo">IAccessControlEditorDialogProvider.GetAccessListInfo(SI_OBJECT_INFO_Flags, SI_ACCESS[], UInt32)</a><br />

## See Also


#### Reference
<a href="T_Vanara_Security_AccessControl_GenericProvider">GenericProvider Class</a><br /><a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl Namespace</a><br />