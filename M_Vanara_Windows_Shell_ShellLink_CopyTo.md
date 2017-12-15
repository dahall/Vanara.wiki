# ShellLink.CopyTo Method 
 

Copies an existing file to a new file, allowing the overwriting of an existing file.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Shell">Vanara.Windows.Shell</a><br />**Assembly:**&nbsp;Vanara.Windows.Shell (in Vanara.Windows.Shell.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public ShellLink CopyTo(
	string destShellLink,
	bool overwrite = false
)
```

**VB**<br />
``` VB
Public Function CopyTo ( 
	destShellLink As String,
	Optional overwrite As Boolean = false
) As ShellLink
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Windows.Shell/ShellLink.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>destShellLink</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the new file to copy to.</dd><dt>overwrite (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`true` to allow an existing file to be overwritten; otherwise `false`.</dd></dl>

#### Return Value
Type: <a href="T_Vanara_Windows_Shell_ShellLink">ShellLink</a><br />A new file, or an overwrite of an existing file if overwrite is true. If the file exists and overwrite is false, an IOException is thrown.

## See Also


#### Reference
<a href="T_Vanara_Windows_Shell_ShellLink">ShellLink Class</a><br /><a href="N_Vanara_Windows_Shell">Vanara.Windows.Shell Namespace</a><br />