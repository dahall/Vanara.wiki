# ResourceId&nbsp;Implicit Conversion (String to ResourceId)
 

Performs an implicit conversion from <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> to <a href="T_Vanara_PInvoke_ResourceId">ResourceId</a>.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static implicit operator ResourceId (
	string resName
)
```

**VB**<br />
``` VB
Public Shared Widening Operator CType ( 
	resName As String
) As ResourceId
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/ResourceId.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>resName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the resource.</dd></dl>

#### Return Value
Type: <a href="T_Vanara_PInvoke_ResourceId">ResourceId</a><br />The result of the conversion.

## See Also


#### Reference
<a href="T_Vanara_PInvoke_ResourceId">ResourceId Structure</a><br /><a href="Overload_Vanara_PInvoke_ResourceId_op_Implicit">Implicit Overload</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />