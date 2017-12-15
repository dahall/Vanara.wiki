# ShellLink.SetAccessControl Method 
 

Applies access control list (ACL) entries described by a FileSecurity object to the file described by the current FileInfo object.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Shell">Vanara.Windows.Shell</a><br />**Assembly:**&nbsp;Vanara.Windows.Shell (in Vanara.Windows.Shell.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public void SetAccessControl(
	FileSecurity fileSecurity
)
```

**VB**<br />
``` VB
Public Sub SetAccessControl ( 
	fileSecurity As FileSecurity
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Windows.Shell/ShellLink.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>fileSecurity</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/hdwe2zfh" target="_blank">System.Security.AccessControl.FileSecurity</a><br />A FileSecurity object that describes an access control list (ACL) entry to apply to the current file.</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_Windows_Shell_ShellLink">ShellLink Class</a><br /><a href="N_Vanara_Windows_Shell">Vanara.Windows.Shell Namespace</a><br />