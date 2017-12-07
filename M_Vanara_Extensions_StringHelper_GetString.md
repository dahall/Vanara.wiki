# StringHelper.GetString Method 
 

Allocates a managed String and copies all characters up to the first null character from a string stored in unmanaged memory into it.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public static string GetString(
	IntPtr ptr,
	CharSet charSet = CharSet.Auto
)
```

**VB**<br />
``` VB
Public Shared Function GetString ( 
	ptr As IntPtr,
	Optional charSet As CharSet = CharSet.Auto
) As String
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/Extensions/StringHelper.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>ptr</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />The address of the first character.</dd><dt>charSet (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/aw448d0k" target="_blank">System.Runtime.InteropServices.CharSet</a><br />The character set of the string.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A managed string that holds a copy of the unmanaged string if the value of the *ptr* parameter is not null; otherwise, this method returns null.

## See Also


#### Reference
<a href="T_Vanara_Extensions_StringHelper">StringHelper Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />