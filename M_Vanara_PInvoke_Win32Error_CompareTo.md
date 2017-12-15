# Win32Error.CompareTo Method (Object)
 

Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public int CompareTo(
	Object obj
)
```

**VB**<br />
``` VB
Public Function CompareTo ( 
	obj As Object
) As Integer
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinError/Win32Error.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />An object to compare with this instance.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />A value that indicates the relative order of the objects being compared. The return value has these meanings: Value Meaning Less than zero This instance precedes *obj* in the sort order. Zero This instance occurs in the same position in the sort order as *obj*. Greater than zero This instance follows *obj* in the sort order.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/4ah99705" target="_blank">IComparable.CompareTo(Object)</a><br />

## See Also


#### Reference
<a href="T_Vanara_PInvoke_Win32Error">Win32Error Structure</a><br /><a href="Overload_Vanara_PInvoke_Win32Error_CompareTo">CompareTo Overload</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />