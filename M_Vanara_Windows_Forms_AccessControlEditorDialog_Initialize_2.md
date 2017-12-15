# AccessControlEditorDialog.Initialize Method (String, String, Boolean, ResourceType, Byte[], String)
 

Initializes the dialog with a known resource type.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public void Initialize(
	string displayName,
	string fullName,
	bool isContainer,
	ResourceType resourceType,
	byte[] sd,
	string targetServer = null
)
```

**VB**<br />
``` VB
Public Sub Initialize ( 
	displayName As String,
	fullName As String,
	isContainer As Boolean,
	resourceType As ResourceType,
	sd As Byte(),
	Optional targetServer As String = Nothing
)
```


#### Parameters
&nbsp;<dl><dt>displayName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The display name.</dd><dt>fullName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The full name.</dd><dt>isContainer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if set to `true` [is container].</dd><dt>resourceType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/3hbb3b03" target="_blank">System.Security.AccessControl.ResourceType</a><br />Type of the resource.</dd><dt>sd</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The raw security descriptor.</dd><dt>targetServer (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The target server.</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_AccessControlEditorDialog">AccessControlEditorDialog Class</a><br /><a href="Overload_Vanara_Windows_Forms_AccessControlEditorDialog_Initialize">Initialize Overload</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />