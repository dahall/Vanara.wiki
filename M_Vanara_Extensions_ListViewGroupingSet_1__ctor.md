# ListViewGroupingSet(*T*) Constructor 
 

Initializes a new instance of the <a href="T_Vanara_Extensions_ListViewGroupingSet_1">ListViewGroupingSet(T)</a> class.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public ListViewGroupingSet(
	Converter<T, ListViewGroup> converter = null
)
```

**VB**<br />
``` VB
Public Sub New ( 
	Optional converter As Converter(Of T, ListViewGroup) = Nothing
)
```


#### Parameters
&nbsp;<dl><dt>converter (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/kt456a2y" target="_blank">System.Converter</a>(<a href="T_Vanara_Extensions_ListViewGroupingSet_1">*T*</a>, <a href="http://msdn2.microsoft.com/en-us/library/916092y2" target="_blank">ListViewGroup</a>)<br />The converter to take the *T* and convert it to a <a href="http://msdn2.microsoft.com/en-us/library/916092y2" target="_blank">ListViewGroup</a>. If *T* is not <a href="http://msdn2.microsoft.com/en-us/library/916092y2" target="_blank">ListViewGroup</a>, an exception is thrown.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/03tbzscz" target="_blank">InvalidCastException</a></td><td>Generic type T must be convertible to a ListViewGroup.</td></tr></table>

## See Also


#### Reference
<a href="T_Vanara_Extensions_ListViewGroupingSet_1">ListViewGroupingSet(T) Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />