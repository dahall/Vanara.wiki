# FileInfoExtension.GetPhysicalLength Method 
 

Gets the length of the file on the disk. If the file is compressed, this will return the compressed size.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.SystemServices (in Vanara.SystemServices.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static ulong GetPhysicalLength(
	this FileInfo fi
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetPhysicalLength ( 
	fi As FileInfo
) As ULong
```

<a href="https://github.com/dahall/Vanara/blob/master/src/System/Extensions/FileInfoExtension.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>fi</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/akth6b1k" target="_blank">System.IO.FileInfo</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/akth6b1k" target="_blank">FileInfo</a> instance.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">UInt64</a><br />The actual size of the file on the disk in bytes, compressed or uncompressed.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/akth6b1k" target="_blank">FileInfo</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Vanara_Extensions_FileInfoExtension">FileInfoExtension Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />