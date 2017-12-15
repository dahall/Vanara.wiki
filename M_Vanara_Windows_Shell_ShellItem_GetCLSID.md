# ShellItem.GetCLSID Method 
 

Gets the CLSID of a supplied property key.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Shell">Vanara.Windows.Shell</a><br />**Assembly:**&nbsp;Vanara.Windows.Shell (in Vanara.Windows.Shell.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public Guid GetCLSID(
	Guid key
)
```

**VB**<br />
``` VB
Public Function GetCLSID ( 
	key As Guid
) As Guid
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Windows.Shell/ShellItem.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />The property key.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />The CLSID related to the property key.

## See Also


#### Reference
<a href="T_Vanara_Windows_Shell_ShellItem">ShellItem Class</a><br /><a href="N_Vanara_Windows_Shell">Vanara.Windows.Shell Namespace</a><br />