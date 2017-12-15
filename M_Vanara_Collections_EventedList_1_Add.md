# EventedList(*T*).Add Method 
 

Adds an item to the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a>.

**Namespace:**&nbsp;<a href="N_Vanara_Collections">Vanara.Collections</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public void Add(
	T item
)
```

**VB**<br />
``` VB
Public Sub Add ( 
	item As T
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/Collections/EventedList.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_Vanara_Collections_EventedList_1">*T*</a><br />The object to add to the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a>.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/63ywd54z" target="_blank">ICollection(T).Add(T)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>The <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a> is read-only.</td></tr></table>

## See Also


#### Reference
<a href="T_Vanara_Collections_EventedList_1">EventedList(T) Class</a><br /><a href="N_Vanara_Collections">Vanara.Collections Namespace</a><br />