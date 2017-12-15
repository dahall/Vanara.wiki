# SYSTEMTIME Constructor (DateTime, DateTimeKind)
 

Initializes a new instance of the <a href="T_Vanara_PInvoke_SYSTEMTIME">SYSTEMTIME</a> struct with a <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public SYSTEMTIME(
	DateTime dt,
	DateTimeKind toKind = DateTimeKind.Unspecified
)
```

**VB**<br />
``` VB
Public Sub New ( 
	dt As DateTime,
	Optional toKind As DateTimeKind = DateTimeKind.Unspecified
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinBase/SYSTEMTIME.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>dt</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">System.DateTime</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> value.</dd><dt>toKind (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/shx7s921" target="_blank">System.DateTimeKind</a><br />Indicates whether the <a href="T_Vanara_PInvoke_SYSTEMTIME">SYSTEMTIME</a> should represent the local, universal or unknown time.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>dt - Year value must be 1601 through 30827</td></tr></table>

## See Also


#### Reference
<a href="T_Vanara_PInvoke_SYSTEMTIME">SYSTEMTIME Structure</a><br /><a href="Overload_Vanara_PInvoke_SYSTEMTIME__ctor">SYSTEMTIME Overload</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />