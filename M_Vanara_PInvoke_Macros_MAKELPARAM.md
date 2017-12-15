# Macros.MAKELPARAM Method 
 

Creates a value for use as an lParam parameter in a message. The macro concatenates the specified values.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static IntPtr MAKELPARAM(
	ushort wLow,
	ushort wHigh
)
```

**VB**<br />
``` VB
Public Shared Function MAKELPARAM ( 
	wLow As UShort,
	wHigh As UShort
) As IntPtr
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinUser/Macros.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>wLow</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The low-order word of the new value.</dd><dt>wHigh</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The high-order word of the new value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a><br />The return value is an LPARAM value.

## See Also


#### Reference
<a href="T_Vanara_PInvoke_Macros">Macros Class</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />