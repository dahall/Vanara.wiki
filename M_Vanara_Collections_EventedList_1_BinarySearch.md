# EventedList(*T*).BinarySearch Method (Int32, Int32, *T*, IComparer(*T*))
 

Searches a range of elements in the sorted <a href="T_Vanara_Collections_EventedList_1">EventedList(T)</a> for an element using the specified comparer and returns the zero-based index of the element.

**Namespace:**&nbsp;<a href="N_Vanara_Collections">Vanara.Collections</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public int BinarySearch(
	int index,
	int count,
	T item,
	IComparer<T> comparer
)
```

**VB**<br />
``` VB
Public Function BinarySearch ( 
	index As Integer,
	count As Integer,
	item As T,
	comparer As IComparer(Of T)
) As Integer
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/Collections/EventedList.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based starting index of the range to search.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The length of the range to search.</dd><dt>item</dt><dd>Type: <a href="T_Vanara_Collections_EventedList_1">*T*</a><br />The object to locate. The value can be null for reference types.</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">System.Collections.Generic.IComparer</a>(<a href="T_Vanara_Collections_EventedList_1">*T*</a>)<br />The <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer(T)</a> implementation to use when comparing elements, or null to use the default comparer <a href="http://msdn2.microsoft.com/en-us/library/azhsac5f" target="_blank">Default</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The zero-based index of item in the sorted <a href="T_Vanara_Collections_EventedList_1">EventedList(T)</a>, if item is found; otherwise, a negative number that is the bitwise complement of the index of the next element that is larger than item or, if there is no larger element, the bitwise complement of <a href="P_Vanara_Collections_EventedList_1_Count">Count</a>.

## See Also


#### Reference
<a href="T_Vanara_Collections_EventedList_1">EventedList(T) Class</a><br /><a href="Overload_Vanara_Collections_EventedList_1_BinarySearch">BinarySearch Overload</a><br /><a href="N_Vanara_Collections">Vanara.Collections Namespace</a><br />