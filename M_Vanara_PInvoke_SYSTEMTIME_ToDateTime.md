# SYSTEMTIME.ToDateTime Method 
 

Converts this <a href="T_Vanara_PInvoke_SYSTEMTIME">SYSTEMTIME</a> instance to a <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> instance.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public DateTime ToDateTime(
	DateTimeKind kind
)
```

**VB**<br />
``` VB
Public Function ToDateTime ( 
	kind As DateTimeKind
) As DateTime
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinBase/SYSTEMTIME.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>kind</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/shx7s921" target="_blank">System.DateTimeKind</a><br />Indicates whether this <a href="T_Vanara_PInvoke_SYSTEMTIME">SYSTEMTIME</a> instance is local, universal or neither.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a><br />An equivalent <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> value.

## See Also


#### Reference
<a href="T_Vanara_PInvoke_SYSTEMTIME">SYSTEMTIME Structure</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />