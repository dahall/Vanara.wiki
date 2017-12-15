# FileTimeExtensions.MakeFILETIME Method 
 

Creates a <a href="http://msdn2.microsoft.com/en-us/library/sebaea1s" target="_blank">FILETIME</a> from a 64-bit value.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static FILETIME MakeFILETIME(
	ulong ul
)
```

**VB**<br />
``` VB
Public Shared Function MakeFILETIME ( 
	ul As ULong
) As FILETIME
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/Extensions/FileTimeExtensions.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>ul</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">System.UInt64</a><br />The value to be converted.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/sebaea1s" target="_blank">FILETIME</a><br />The return value is a <a href="http://msdn2.microsoft.com/en-us/library/sebaea1s" target="_blank">FILETIME</a> created from the supplied 64-bit value.

## See Also


#### Reference
<a href="T_Vanara_Extensions_FileTimeExtensions">FileTimeExtensions Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />