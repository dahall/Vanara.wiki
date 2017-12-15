# GenericProvider.PropertySheetPageCallback Method 
 

Callback method for the property pages.

**Namespace:**&nbsp;<a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public virtual void PropertySheetPageCallback(
	IntPtr hwnd,
	PropertySheetCallbackMessage uMsg,
	SI_PAGE_TYPE uPage
)
```

**VB**<br />
``` VB
Public Overridable Sub PropertySheetPageCallback ( 
	hwnd As IntPtr,
	uMsg As PropertySheetCallbackMessage,
	uPage As SI_PAGE_TYPE
)
```


#### Parameters
&nbsp;<dl><dt>hwnd</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />The HWND.</dd><dt>uMsg</dt><dd>Type: PropertySheetCallbackMessage<br />The message.</dd><dt>uPage</dt><dd>Type: SI_PAGE_TYPE<br />The page type.</dd></dl>

#### Implements
<a href="M_Vanara_Security_AccessControl_IAccessControlEditorDialogProvider_PropertySheetPageCallback">IAccessControlEditorDialogProvider.PropertySheetPageCallback(IntPtr, PropertySheetCallbackMessage, SI_PAGE_TYPE)</a><br />

## See Also


#### Reference
<a href="T_Vanara_Security_AccessControl_GenericProvider">GenericProvider Class</a><br /><a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl Namespace</a><br />