# IEnumFromNext(*TItem*).TryGetNext Delegate
 

Delegate that gets the next value in an enumeration and returns true or returns false to indicate there are no more items in the enumeration.

**Namespace:**&nbsp;<a href="N_Vanara_Collections">Vanara.Collections</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public delegate bool TryGetNext(
	out TItem value
)
```

**VB**<br />
``` VB
Public Delegate Function TryGetNext ( 
	<OutAttribute> ByRef value As TItem
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="T_Vanara_Collections_IEnumFromNext_1">*TItem*</a><br />The value, on success, of the next item.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if an item is returned, otherwise `false`.

## See Also


#### Reference
<a href="N_Vanara_Collections">Vanara.Collections Namespace</a><br />