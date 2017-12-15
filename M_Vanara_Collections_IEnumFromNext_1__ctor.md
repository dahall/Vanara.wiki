# IEnumFromNext(*TItem*) Constructor 
 

Initializes a new instance of the <a href="T_Vanara_Collections_IEnumFromNext_1">IEnumFromNext(TItem)</a> class.

**Namespace:**&nbsp;<a href="N_Vanara_Collections">Vanara.Collections</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public IEnumFromNext(
	IEnumFromNext(TItem).TryGetNext next,
	Action reset
)
```

**VB**<br />
``` VB
Public Sub New ( 
	next As IEnumFromNext(TItem).TryGetNext,
	reset As Action
)
```


#### Parameters
&nbsp;<dl><dt>next</dt><dd>Type: <a href="T_Vanara_Collections_IEnumFromNext_1_TryGetNext">Vanara.Collections.IEnumFromNext(TItem).TryGetNext</a><br />The method used to try to get the next item in the enumeration.</dd><dt>reset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">System.Action</a><br />The method used to reset the enumeration to the first element.</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_Collections_IEnumFromNext_1">IEnumFromNext(TItem) Class</a><br /><a href="N_Vanara_Collections">Vanara.Collections Namespace</a><br />