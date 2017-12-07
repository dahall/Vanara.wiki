# EventedList(*T*).Enumerator.MoveNext Method 
 

Advances the enumerator to the next element of the collection.

**Namespace:**&nbsp;<a href="N_Vanara_Collections">Vanara.Collections</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public bool MoveNext()
```

**VB**<br />
``` VB
Public Function MoveNext As Boolean
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/Collections/EventedList.cs" title="View the source code">View Source</a><br />

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the enumerator was successfully advanced to the next element; false if the enumerator has passed the end of the collection.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ycwa4b0c" target="_blank">IEnumerator.MoveNext()</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>The collection was modified after the enumerator was created.</td></tr></table>

## See Also


#### Reference
<a href="T_Vanara_Collections_EventedList_1_Enumerator">EventedList(T).Enumerator Structure</a><br /><a href="N_Vanara_Collections">Vanara.Collections Namespace</a><br />