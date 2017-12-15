# ListViewGroupingSet(*T*).Add Method 
 

Adds the specified group and matching condition to the set.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public void Add(
	T group,
	Predicate<ListViewItem> condition
)
```

**VB**<br />
``` VB
Public Sub Add ( 
	group As T,
	condition As Predicate(Of ListViewItem)
)
```


#### Parameters
&nbsp;<dl><dt>group</dt><dd>Type: <a href="T_Vanara_Extensions_ListViewGroupingSet_1">*T*</a><br />The group.</dd><dt>condition</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">System.Predicate</a>(<a href="http://msdn2.microsoft.com/en-us/library/190b53wz" target="_blank">ListViewItem</a>)<br />The condition for <a href="http://msdn2.microsoft.com/en-us/library/190b53wz" target="_blank">ListViewItem</a> instances to be added to the group.</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_Extensions_ListViewGroupingSet_1">ListViewGroupingSet(T) Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />