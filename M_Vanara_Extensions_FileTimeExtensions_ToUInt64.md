# FileTimeExtensions.ToUInt64 Method 
 

Converts a <a href="http://msdn2.microsoft.com/en-us/library/sebaea1s" target="_blank">FILETIME</a> structure to its 64-bit representation.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static ulong ToUInt64(
	this FILETIME ft
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function ToUInt64 ( 
	ft As FILETIME
) As ULong
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/Extensions/FileTimeExtensions.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>ft</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/sebaea1s" target="_blank">System.Runtime.InteropServices.ComTypes.FILETIME</a><br />The value to be converted.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">UInt64</a><br />The return value is a 64-bit value that represented the <a href="http://msdn2.microsoft.com/en-us/library/sebaea1s" target="_blank">FILETIME</a>.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/sebaea1s" target="_blank">FILETIME</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Vanara_Extensions_FileTimeExtensions">FileTimeExtensions Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />