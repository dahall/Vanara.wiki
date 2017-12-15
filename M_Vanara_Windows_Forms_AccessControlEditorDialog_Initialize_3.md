# AccessControlEditorDialog.Initialize Method (String, String, Boolean, IAccessControlEditorDialogProvider, Byte[], String)
 

Initializes the dialog with a custom provider.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public void Initialize(
	string displayName,
	string fullObjectName,
	bool isContainer,
	IAccessControlEditorDialogProvider customProvider,
	byte[] sd,
	string targetServer = null
)
```

**VB**<br />
``` VB
Public Sub Initialize ( 
	displayName As String,
	fullObjectName As String,
	isContainer As Boolean,
	customProvider As IAccessControlEditorDialogProvider,
	sd As Byte(),
	Optional targetServer As String = Nothing
)
```


#### Parameters
&nbsp;<dl><dt>displayName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The object name.</dd><dt>fullObjectName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Full name of the object.</dd><dt>isContainer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Set to `true` if object is a container.</dd><dt>customProvider</dt><dd>Type: <a href="T_Vanara_Security_AccessControl_IAccessControlEditorDialogProvider">Vanara.Security.AccessControl.IAccessControlEditorDialogProvider</a><br />The custom provider.</dd><dt>sd</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The binary Security Descriptor.</dd><dt>targetServer (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The target server.</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_AccessControlEditorDialog">AccessControlEditorDialog Class</a><br /><a href="Overload_Vanara_Windows_Forms_AccessControlEditorDialog_Initialize">Initialize Overload</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />