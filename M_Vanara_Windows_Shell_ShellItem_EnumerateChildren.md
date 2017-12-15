# ShellItem.EnumerateChildren Method 
 

Enumerates all children of this item. If this item is not a folder/container, this method will return an empty enumeration.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Shell">Vanara.Windows.Shell</a><br />**Assembly:**&nbsp;Vanara.Windows.Shell (in Vanara.Windows.Shell.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public IEnumerable<ShellItem> EnumerateChildren(
	SHCONTF filter = SHCONTF.SHCONTF_FOLDERS|SHCONTF.SHCONTF_NONFOLDERS|SHCONTF.SHCONTF_INCLUDEHIDDEN
)
```

**VB**<br />
``` VB
Public Function EnumerateChildren ( 
	Optional filter As SHCONTF = SHCONTF.SHCONTF_FOLDERS Or SHCONTF.SHCONTF_NONFOLDERS Or SHCONTF.SHCONTF_INCLUDEHIDDEN
) As IEnumerable(Of ShellItem)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Windows.Shell/ShellItem.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>filter (Optional)</dt><dd>Type: SHCONTF<br />A filter for the types of children to enumerate.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_Vanara_Windows_Shell_ShellItem">ShellItem</a>)<br />An enumerated list of children matching the filter.

## See Also


#### Reference
<a href="T_Vanara_Windows_Shell_ShellItem">ShellItem Class</a><br /><a href="N_Vanara_Windows_Shell">Vanara.Windows.Shell Namespace</a><br />