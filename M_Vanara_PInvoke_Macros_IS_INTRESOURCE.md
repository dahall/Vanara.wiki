# Macros.IS_INTRESOURCE Method 
 

Determines whether a value is an integer identifier for a resource.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static bool IS_INTRESOURCE(
	IntPtr ptr
)
```

**VB**<br />
``` VB
Public Shared Function IS_INTRESOURCE ( 
	ptr As IntPtr
) As Boolean
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinUser/Macros.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>ptr</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />The pointer to be tested whether it contains an integer resource identifier.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />If the value is a resource identifier, the return value is TRUE. Otherwise, the return value is FALSE.

## See Also


#### Reference
<a href="T_Vanara_PInvoke_Macros">Macros Class</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />