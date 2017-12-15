# ShellFileInfo.GetIcon Method 
 

Gets the icon defined by the set of flags provided.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Shell">Vanara.Windows.Shell</a><br />**Assembly:**&nbsp;Vanara.Windows.Shell (in Vanara.Windows.Shell.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public Icon GetIcon(
	ShellIconType iconType = ShellIconType.Large
)
```

**VB**<br />
``` VB
Public Function GetIcon ( 
	Optional iconType As ShellIconType = ShellIconType.Large
) As Icon
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Windows.Shell/ShellFileInfo.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>iconType (Optional)</dt><dd>Type: <a href="T_Vanara_Windows_Shell_ShellIconType">Vanara.Windows.Shell.ShellIconType</a><br />Flags to specify type of the icon.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/wkat843k" target="_blank">Icon</a><br /><a href="http://msdn2.microsoft.com/en-us/library/wkat843k" target="_blank">Icon</a> if successful; `null` otherwise.

## See Also


#### Reference
<a href="T_Vanara_Windows_Shell_ShellFileInfo">ShellFileInfo Class</a><br /><a href="N_Vanara_Windows_Shell">Vanara.Windows.Shell Namespace</a><br />