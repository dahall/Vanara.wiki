# StringHelper.RefreshString Method 
 

Refreshes the memory block from the unmanaged COM task allocator and copies the contents of a new managed String.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static bool RefreshString(
	ref IntPtr ptr,
	out uint charLen,
	string s,
	CharSet charSet = CharSet.Auto
)
```

**VB**<br />
``` VB
Public Shared Function RefreshString ( 
	ByRef ptr As IntPtr,
	<OutAttribute> ByRef charLen As UInteger,
	s As String,
	Optional charSet As CharSet = CharSet.Auto
) As Boolean
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/Extensions/StringHelper.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>ptr</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />The address of the first character.</dd><dt>charLen</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />Receives the new character length of the allocated memory block.</dd><dt>s</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A managed string to be copied.</dd><dt>charSet (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/aw448d0k" target="_blank">System.Runtime.InteropServices.CharSet</a><br />The character set of the string.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the memory block was reallocated; `false` if set to null.

## See Also


#### Reference
<a href="T_Vanara_Extensions_StringHelper">StringHelper Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />