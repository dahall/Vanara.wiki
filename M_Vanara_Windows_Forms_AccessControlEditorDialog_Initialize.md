# AccessControlEditorDialog.Initialize Method (Object)
 

Initializes the dialog with the specified known object.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public void Initialize(
	Object knownObject
)
```

**VB**<br />
``` VB
Public Sub Initialize ( 
	knownObject As Object
)
```


#### Parameters
&nbsp;<dl><dt>knownObject</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The known object. See Remarks section for acceptable object types.</dd></dl>

## Remarks
Known objects can include:
&nbsp;<ul><li>System.IO.Pipes.PipeStream</li><li><a href="http://msdn2.microsoft.com/en-us/library/73zz66k2" target="_blank">EventWaitHandle</a></li><li><a href="http://msdn2.microsoft.com/en-us/library/8s2fzb02" target="_blank">DirectoryInfo</a></li><li><a href="http://msdn2.microsoft.com/en-us/library/akth6b1k" target="_blank">FileInfo</a></li><li><a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a></li><li><a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a></li><li>System.Win32.RegistryKey</li><li><a href="http://msdn2.microsoft.com/en-us/library/kt3k0k2h" target="_blank">Semaphore</a></li><li>System.IO.MemoryMappedFiles.MemoryMappedFile</li><li><a href="http://msdn2.microsoft.com/en-us/library/2z9wa9db" target="_blank">CommonObjectSecurity</a> or derived class. `Note:` When using this option, be sure to set the <a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_ObjectIsContainer">ObjectIsContainer</a>, <a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_ResourceType">ResourceType</a>, <a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_ObjectName">ObjectName</a>, and <a href="P_Vanara_Windows_Forms_AccessControlEditorDialog_ServerName">ServerName</a> properties.</li><li>Any object that supports the following methods and properties:
&nbsp;<ul><li>
```
GetAccessControl()
```
 or 
```
GetAccessControl(AccessControlSections)
```
 method</li><li>
```
SetAccessControl(CommonObjectSecurity)
```
 method</li><li>
```
Name
```
 or 
```
FullName
```
 property</li></ul></li></ul>

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_AccessControlEditorDialog">AccessControlEditorDialog Class</a><br /><a href="Overload_Vanara_Windows_Forms_AccessControlEditorDialog_Initialize">Initialize Overload</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />