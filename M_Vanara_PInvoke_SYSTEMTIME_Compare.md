# SYSTEMTIME.Compare Method 
 

Compares two instances of <a href="T_Vanara_PInvoke_SYSTEMTIME">SYSTEMTIME</a> and returns an integer that indicates whether the first instance is earlier than, the same as, or later than the second instance.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static int Compare(
	SYSTEMTIME t1,
	SYSTEMTIME t2
)
```

**VB**<br />
``` VB
Public Shared Function Compare ( 
	t1 As SYSTEMTIME,
	t2 As SYSTEMTIME
) As Integer
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinBase/SYSTEMTIME.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>t1</dt><dd>Type: <a href="T_Vanara_PInvoke_SYSTEMTIME">Vanara.PInvoke.SYSTEMTIME</a><br />The first object to compare.</dd><dt>t2</dt><dd>Type: <a href="T_Vanara_PInvoke_SYSTEMTIME">Vanara.PInvoke.SYSTEMTIME</a><br />The second object to compare.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />A signed number indicating the relative values of t1 and t2.
&nbsp;<table><tr><th>Value Type</th><th>Condition</th></tr><tr><td>Less than zero</td><td>t1 is earlier than t2.</td></tr><tr><td>Zero</td><td>t1 is the same as t2.</td></tr><tr><td>Greater than zero</td><td>t1 is later than t2.</td></tr></table>

## See Also


#### Reference
<a href="T_Vanara_PInvoke_SYSTEMTIME">SYSTEMTIME Structure</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />