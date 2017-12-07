# StringHelper.GetCharSize Method 
 

Gets the size of a character defined by the supplied <a href="http://msdn2.microsoft.com/en-us/library/aw448d0k" target="_blank">CharSet</a>.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public static int GetCharSize(
	CharSet charSet = CharSet.Auto
)
```

**VB**<br />
``` VB
Public Shared Function GetCharSize ( 
	Optional charSet As CharSet = CharSet.Auto
) As Integer
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/Extensions/StringHelper.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>charSet (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/aw448d0k" target="_blank">System.Runtime.InteropServices.CharSet</a><br />The character set to size.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The size of a standard character, in bytes, from *charSet*.

## See Also


#### Reference
<a href="T_Vanara_Extensions_StringHelper">StringHelper Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />