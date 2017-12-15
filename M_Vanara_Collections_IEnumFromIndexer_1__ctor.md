# IEnumFromIndexer(*TItem*) Constructor 
 

Initializes a new instance of the <a href="T_Vanara_Collections_IEnumFromIndexer_1">IEnumFromIndexer(TItem)</a> class.

**Namespace:**&nbsp;<a href="N_Vanara_Collections">Vanara.Collections</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public IEnumFromIndexer(
	Func<uint> getCount,
	Func<uint, TItem> indexer,
	uint startIndex = 0
)
```

**VB**<br />
``` VB
Public Sub New ( 
	getCount As Func(Of UInteger),
	indexer As Func(Of UInteger, TItem),
	Optional startIndex As UInteger = 0
)
```


#### Parameters
&nbsp;<dl><dt>getCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">System.Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a>)<br />The method used to get the total count of items.</dd><dt>indexer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a>, <a href="T_Vanara_Collections_IEnumFromIndexer_1">*TItem*</a>)<br />The method used to get a single item.</dd><dt>startIndex (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The index at which the collection begins (usually 1 or 0).</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_Collections_IEnumFromIndexer_1">IEnumFromIndexer(TItem) Class</a><br /><a href="N_Vanara_Collections">Vanara.Collections Namespace</a><br />