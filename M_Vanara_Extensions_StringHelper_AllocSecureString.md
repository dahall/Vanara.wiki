# StringHelper.AllocSecureString Method 
 

Copies the contents of a managed <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a> object to a block of memory allocated from the unmanaged COM task allocator.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public static IntPtr AllocSecureString(
	SecureString s,
	CharSet charSet = CharSet.Auto
)
```

**VB**<br />
``` VB
Public Shared Function AllocSecureString ( 
	s As SecureString,
	Optional charSet As CharSet = CharSet.Auto
) As IntPtr
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/Extensions/StringHelper.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>s</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">System.Security.SecureString</a><br />The managed object to copy.</dd><dt>charSet (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/aw448d0k" target="_blank">System.Runtime.InteropServices.CharSet</a><br />The character set.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a><br />The address, in unmanaged memory, where the *s* parameter was copied to, or 0 if a null object was supplied.

## See Also


#### Reference
<a href="T_Vanara_Extensions_StringHelper">StringHelper Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />