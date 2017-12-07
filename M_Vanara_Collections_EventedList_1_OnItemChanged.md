# EventedList(*T*).OnItemChanged Method 
 

Called when [set].

**Namespace:**&nbsp;<a href="N_Vanara_Collections">Vanara.Collections</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
protected virtual void OnItemChanged(
	int index,
	T oldValue,
	T newValue
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnItemChanged ( 
	index As Integer,
	oldValue As T,
	newValue As T
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/Collections/EventedList.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index.</dd><dt>oldValue</dt><dd>Type: <a href="T_Vanara_Collections_EventedList_1">*T*</a><br />The old value.</dd><dt>newValue</dt><dd>Type: <a href="T_Vanara_Collections_EventedList_1">*T*</a><br />The new value.</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_Collections_EventedList_1">EventedList(T) Class</a><br /><a href="N_Vanara_Collections">Vanara.Collections Namespace</a><br />