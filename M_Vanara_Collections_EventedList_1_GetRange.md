# EventedList(*T*).GetRange Method 
 

Gets the range of items and returns then in another list.

**Namespace:**&nbsp;<a href="N_Vanara_Collections">Vanara.Collections</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public EventedList<T> GetRange(
	int index,
	int count
)
```

**VB**<br />
``` VB
Public Function GetRange ( 
	index As Integer,
	count As Integer
) As EventedList(Of T)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/Collections/EventedList.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The starting index.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The count of items to place in the list.</dd></dl>

#### Return Value
Type: <a href="T_Vanara_Collections_EventedList_1">EventedList</a>(<a href="T_Vanara_Collections_EventedList_1">*T*</a>)<br />An <a href="T_Vanara_Collections_EventedList_1">EventedList(T)</a> with the requested items.

## See Also


#### Reference
<a href="T_Vanara_Collections_EventedList_1">EventedList(T) Class</a><br /><a href="N_Vanara_Collections">Vanara.Collections Namespace</a><br />