# FileTimeExtensions.Equals Method 
 

Compares two <a href="http://msdn2.microsoft.com/en-us/library/sebaea1s" target="_blank">FILETIME</a> structures for equality.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static bool Equals(
	FILETIME ft1,
	FILETIME ft2
)
```

**VB**<br />
``` VB
Public Shared Function Equals ( 
	ft1 As FILETIME,
	ft2 As FILETIME
) As Boolean
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/Extensions/FileTimeExtensions.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>ft1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/sebaea1s" target="_blank">System.Runtime.InteropServices.ComTypes.FILETIME</a><br />The first <a href="http://msdn2.microsoft.com/en-us/library/sebaea1s" target="_blank">FILETIME</a> value.</dd><dt>ft2</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/sebaea1s" target="_blank">System.Runtime.InteropServices.ComTypes.FILETIME</a><br />The second <a href="http://msdn2.microsoft.com/en-us/library/sebaea1s" target="_blank">FILETIME</a> value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the current object is equal to the *ft2* parameter; otherwise, false.

## See Also


#### Reference
<a href="T_Vanara_Extensions_FileTimeExtensions">FileTimeExtensions Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />