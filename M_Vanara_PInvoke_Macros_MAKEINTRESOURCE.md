# Macros.MAKEINTRESOURCE Method 
 

Converts an integer value to a resource type compatible with the resource-management functions. This macro is used in place of a string containing the name of the resource.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static SafeResourceId MAKEINTRESOURCE(
	int id
)
```

**VB**<br />
``` VB
Public Shared Function MAKEINTRESOURCE ( 
	id As Integer
) As SafeResourceId
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinUser/Macros.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The integer value to be converted.</dd></dl>

#### Return Value
Type: <a href="T_Vanara_PInvoke_SafeResourceId">SafeResourceId</a><br />The return value is string representation of the integer value.

## See Also


#### Reference
<a href="T_Vanara_PInvoke_Macros">Macros Class</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />