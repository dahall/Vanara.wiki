# StringHelper.AllocString Method 
 

Copies the contents of a managed String to a block of memory allocated from the unmanaged COM task allocator.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static IntPtr AllocString(
	string s,
	CharSet charSet = CharSet.Auto
)
```

**VB**<br />
``` VB
Public Shared Function AllocString ( 
	s As String,
	Optional charSet As CharSet = CharSet.Auto
) As IntPtr
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/Extensions/StringHelper.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>s</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A managed string to be copied.</dd><dt>charSet (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/aw448d0k" target="_blank">System.Runtime.InteropServices.CharSet</a><br />The character set.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a><br />The allocated memory block, or 0 if *s* is null.

## See Also


#### Reference
<a href="T_Vanara_Extensions_StringHelper">StringHelper Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />