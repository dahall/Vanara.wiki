# EventedList(*T*).OnItemPropertyChanged Method 
 

Called when [item property changed].

**Namespace:**&nbsp;<a href="N_Vanara_Collections">Vanara.Collections</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
protected virtual void OnItemPropertyChanged(
	Object sender,
	PropertyChangedEventArgs e
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnItemPropertyChanged ( 
	sender As Object,
	e As PropertyChangedEventArgs
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/Collections/EventedList.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>sender</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The sender.</dd><dt>e</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/za55yc6t" target="_blank">System.ComponentModel.PropertyChangedEventArgs</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/za55yc6t" target="_blank">PropertyChangedEventArgs</a> instance containing the event data.</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_Collections_EventedList_1">EventedList(T) Class</a><br /><a href="N_Vanara_Collections">Vanara.Collections Namespace</a><br />