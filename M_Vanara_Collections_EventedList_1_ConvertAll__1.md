# EventedList(*T*).ConvertAll(*TOutput*) Method 
 

Converts all.

**Namespace:**&nbsp;<a href="N_Vanara_Collections">Vanara.Collections</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public EventedList<TOutput> ConvertAll<TOutput>(
	Converter<T, TOutput> converter
)
where TOutput : INotifyPropertyChanged

```

**VB**<br />
``` VB
Public Function ConvertAll(Of TOutput As INotifyPropertyChanged) ( 
	converter As Converter(Of T, TOutput)
) As EventedList(Of TOutput)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/Collections/EventedList.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>converter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/kt456a2y" target="_blank">System.Converter</a>(<a href="T_Vanara_Collections_EventedList_1">*T*</a>, *TOutput*)<br />The converter.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TOutput</dt><dd>The type of the output.</dd></dl>

#### Return Value
Type: <a href="T_Vanara_Collections_EventedList_1">EventedList</a>(*TOutput*)<br />\[Missing <returns> documentation for "M:Vanara.Collections.EventedList`1.ConvertAll``1(System.Converter{`0,``0})"\]

## See Also


#### Reference
<a href="T_Vanara_Collections_EventedList_1">EventedList(T) Class</a><br /><a href="N_Vanara_Collections">Vanara.Collections Namespace</a><br />