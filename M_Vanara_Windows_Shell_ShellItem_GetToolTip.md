# ShellItem.GetToolTip Method 
 

Gets the formatted tool tip text associated with this item.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Shell">Vanara.Windows.Shell</a><br />**Assembly:**&nbsp;Vanara.Windows.Shell (in Vanara.Windows.Shell.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public string GetToolTip(
	QITIP flags = QITIP.QITIPF_DEFAULT
)
```

**VB**<br />
``` VB
Public Function GetToolTip ( 
	Optional flags As QITIP = QITIP.QITIPF_DEFAULT
) As String
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Windows.Shell/ShellItem.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>flags (Optional)</dt><dd>Type: QITIP<br />The format flags.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The tool tip text formatted as per *flags*.

## See Also


#### Reference
<a href="T_Vanara_Windows_Shell_ShellItem">ShellItem Class</a><br /><a href="N_Vanara_Windows_Shell">Vanara.Windows.Shell Namespace</a><br />