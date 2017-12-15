# ShellItem.GetDisplayName Method 
 

Gets a formatted display name for this item.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Shell">Vanara.Windows.Shell</a><br />**Assembly:**&nbsp;Vanara.Windows.Shell (in Vanara.Windows.Shell.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public string GetDisplayName(
	ShellItemDisplayString option
)
```

**VB**<br />
``` VB
Public Function GetDisplayName ( 
	option As ShellItemDisplayString
) As String
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Windows.Shell/ShellItem.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>option</dt><dd>Type: <a href="T_Vanara_Windows_Shell_ShellItemDisplayString">Vanara.Windows.Shell.ShellItemDisplayString</a><br />The formatting options.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A string with the formatted display name if successful; otherwise `null`.

## See Also


#### Reference
<a href="T_Vanara_Windows_Shell_ShellItem">ShellItem Class</a><br /><a href="N_Vanara_Windows_Shell">Vanara.Windows.Shell Namespace</a><br />