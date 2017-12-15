# EventedList(*T*).ListChangedEventArgs(*T*) Constructor (ListChangedType, *T*, Int32, *T*)
 

Initializes a new instance of the <a href="T_Vanara_Collections_EventedList_1_ListChangedEventArgs_1">EventedList(T).ListChangedEventArgs(T)</a> class.

**Namespace:**&nbsp;<a href="N_Vanara_Collections">Vanara.Collections</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public ListChangedEventArgs(
	ListChangedType type,
	T item,
	int itemIndex,
	T oldItem
)
```

**VB**<br />
``` VB
Public Sub New ( 
	type As ListChangedType,
	item As T,
	itemIndex As Integer,
	oldItem As T
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/Collections/EventedList.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9ctay6d0" target="_blank">System.ComponentModel.ListChangedType</a><br />The type of change.</dd><dt>item</dt><dd>Type: <a href="T_Vanara_Collections_EventedList_1_ListChangedEventArgs_1">*T*</a><br />The item that has changed.</dd><dt>itemIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of the changed item.</dd><dt>oldItem</dt><dd>Type: <a href="T_Vanara_Collections_EventedList_1_ListChangedEventArgs_1">*T*</a><br />The old item when an item has changed.</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_Collections_EventedList_1_ListChangedEventArgs_1">EventedList(T).ListChangedEventArgs(T) Class</a><br /><a href="Overload_Vanara_Collections_EventedList_1_ListChangedEventArgs_1__ctor">EventedList(T).ListChangedEventArgs(T) Overload</a><br /><a href="N_Vanara_Collections">Vanara.Collections Namespace</a><br />