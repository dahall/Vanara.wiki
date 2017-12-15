# CorrespondingTypeAttribute.CanSet Method 
 

Determines whether this instance can set the type for the specified enum value.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static bool CanSet(
	Object value,
	Type typeRef
)
```

**VB**<br />
``` VB
Public Shared Function CanSet ( 
	value As Object,
	typeRef As Type
) As Boolean
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/CorrespondingTypeAttribute.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The enumeration value.</dd><dt>typeRef</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />The type supplied by the user to validate.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if this instance can set the specified type; otherwise, `false`.

## See Also


#### Reference
<a href="T_Vanara_InteropServices_CorrespondingTypeAttribute">CorrespondingTypeAttribute Class</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />