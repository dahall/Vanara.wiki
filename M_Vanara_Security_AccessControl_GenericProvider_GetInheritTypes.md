# GenericProvider.GetInheritTypes Method 
 

Gets inheritance information for supported object type.

**Namespace:**&nbsp;<a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public virtual SI_INHERIT_TYPE[] GetInheritTypes()
```

**VB**<br />
``` VB
Public Overridable Function GetInheritTypes As SI_INHERIT_TYPE()
```


#### Return Value
Type: SI_INHERIT_TYPE[]<br />An array of SI_INHERIT_TYPE that includes one entry for each combination of inheritance flags and child object type that you support.

#### Implements
<a href="M_Vanara_Security_AccessControl_IAccessControlEditorDialogProvider_GetInheritTypes">IAccessControlEditorDialogProvider.GetInheritTypes()</a><br />

## See Also


#### Reference
<a href="T_Vanara_Security_AccessControl_GenericProvider">GenericProvider Class</a><br /><a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl Namespace</a><br />