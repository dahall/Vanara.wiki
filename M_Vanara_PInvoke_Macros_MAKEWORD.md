# Macros.MAKEWORD Method 
 

Creates a WORD value by concatenating the specified values.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static ushort MAKEWORD(
	byte bLow,
	byte bHigh
)
```

**VB**<br />
``` VB
Public Shared Function MAKEWORD ( 
	bLow As Byte,
	bHigh As Byte
) As UShort
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinUser/Macros.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>bLow</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The low-order byte of the new value.</dd><dt>bHigh</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The high-order byte of the new value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UInt16</a><br />The return value is a WORD value.

## See Also


#### Reference
<a href="T_Vanara_PInvoke_Macros">Macros Class</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />