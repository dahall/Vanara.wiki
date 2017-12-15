# ShellLink.Create Method 
 

Creates or overwrites a new link file.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Shell">Vanara.Windows.Shell</a><br />**Assembly:**&nbsp;Vanara.Windows.Shell (in Vanara.Windows.Shell.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static ShellLink Create(
	string linkFilename,
	string targetFilename,
	string description = null,
	string workingDirectory = null,
	string arguments = null
)
```

**VB**<br />
``` VB
Public Shared Function Create ( 
	linkFilename As String,
	targetFilename As String,
	Optional description As String = Nothing,
	Optional workingDirectory As String = Nothing,
	Optional arguments As String = Nothing
) As ShellLink
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Windows.Shell/ShellLink.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>linkFilename</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The link filename.</dd><dt>targetFilename</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The full path to the target file.</dd><dt>description (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The description of the link.</dd><dt>workingDirectory (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The working directory for the execution of the target.</dd><dt>arguments (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The arguments for the target's execution.</dd></dl>

#### Return Value
Type: <a href="T_Vanara_Windows_Shell_ShellLink">ShellLink</a><br />An instance of a <a href="T_Vanara_Windows_Shell_ShellLink">ShellLink</a> representing the values supplied.

## See Also


#### Reference
<a href="T_Vanara_Windows_Shell_ShellLink">ShellLink Class</a><br /><a href="N_Vanara_Windows_Shell">Vanara.Windows.Shell Namespace</a><br />