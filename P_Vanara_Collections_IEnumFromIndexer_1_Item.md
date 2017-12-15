# IEnumFromIndexer(*TItem*).Item Property 
 

Gets the item at the specified zero-based index.

**Namespace:**&nbsp;<a href="N_Vanara_Collections">Vanara.Collections</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public TItem this[
	int index
] { get; }
```

**VB**<br />
``` VB
Public ReadOnly Default Property Item ( 
	index As Integer
) As TItem
	Get
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based index.</dd></dl>

#### Property Value
Type: <a href="T_Vanara_Collections_IEnumFromIndexer_1">*TItem*</a><br />The item.

#### Return Value
Type: <a href="T_Vanara_Collections_IEnumFromIndexer_1">*TItem*</a><br />The item at the specified zero-based index.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/hh192387" target="_blank">IReadOnlyList(T).Item(Int32)</a><br />

## See Also


#### Reference
<a href="T_Vanara_Collections_IEnumFromIndexer_1">IEnumFromIndexer(TItem) Class</a><br /><a href="N_Vanara_Collections">Vanara.Collections Namespace</a><br />