# SparseArray(*T*).Remove Method 
 

Removes the first occurrence of a specific object from the ICollection(T).

**Namespace:**&nbsp;<a href="N_Vanara_Collections">Vanara.Collections</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public bool Remove(
	T item
)
```

**VB**<br />
``` VB
Public Function Remove ( 
	item As T
) As Boolean
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/Collections/SparseArray.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_Vanara_Collections_SparseArray_1">*T*</a><br />The object to remove from the ICollection(T).</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if *item* was successfully removed from the ICollection(T); otherwise, false. This method also returns false if *item* is not found in the original ICollection(T).

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/bye7h94w" target="_blank">ICollection(T).Remove(T)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>The ICollection(T) is read-only.</td></tr></table>

## See Also


#### Reference
<a href="T_Vanara_Collections_SparseArray_1">SparseArray(T) Class</a><br /><a href="N_Vanara_Collections">Vanara.Collections Namespace</a><br />