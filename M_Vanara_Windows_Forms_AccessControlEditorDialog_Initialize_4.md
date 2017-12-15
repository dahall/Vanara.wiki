# AccessControlEditorDialog.Initialize Method (String, String, ResourceType)
 

Initializes the dialog with the specified known object.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public void Initialize(
	string fullObjectName,
	string server,
	ResourceType resourceType
)
```

**VB**<br />
``` VB
Public Sub Initialize ( 
	fullObjectName As String,
	server As String,
	resourceType As ResourceType
)
```


#### Parameters
&nbsp;<dl><dt>fullObjectName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Full name of the object.</dd><dt>server</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the server. This value can be `null`.</dd><dt>resourceType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/3hbb3b03" target="_blank">System.Security.AccessControl.ResourceType</a><br />Type of the object resource.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>Unable to create an object from supplied arguments.</td></tr></table>

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_AccessControlEditorDialog">AccessControlEditorDialog Class</a><br /><a href="Overload_Vanara_Windows_Forms_AccessControlEditorDialog_Initialize">Initialize Overload</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />