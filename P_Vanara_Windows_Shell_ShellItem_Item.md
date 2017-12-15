# ShellItem.Item Property 
 

Gets the <a href="T_Vanara_Windows_Shell_ShellItem">ShellItem</a> with the specified child name.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Shell">Vanara.Windows.Shell</a><br />**Assembly:**&nbsp;Vanara.Windows.Shell (in Vanara.Windows.Shell.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public ShellItem this[
	string childName
] { get; }
```

**VB**<br />
``` VB
Public ReadOnly Default Property Item ( 
	childName As String
) As ShellItem
	Get
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Windows.Shell/ShellItem.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>childName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the child item.</dd></dl>

#### Property Value
Type: <a href="T_Vanara_Windows_Shell_ShellItem">ShellItem</a><br />The <a href="T_Vanara_Windows_Shell_ShellItem">ShellItem</a> instance matching *childName*.

#### Return Value
Type: <a href="T_Vanara_Windows_Shell_ShellItem">ShellItem</a><br />The <a href="T_Vanara_Windows_Shell_ShellItem">ShellItem</a> instance matching *childName*, if it exists.

## See Also


#### Reference
<a href="T_Vanara_Windows_Shell_ShellItem">ShellItem Class</a><br /><a href="N_Vanara_Windows_Shell">Vanara.Windows.Shell Namespace</a><br />