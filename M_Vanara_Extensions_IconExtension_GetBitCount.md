# IconExtension.GetBitCount Method 
 

Gets the bit depth of an Icon.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static int GetBitCount(
	this Icon icon
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetBitCount ( 
	icon As Icon
) As Integer
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Extensions/IconExtension.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>icon</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/wkat843k" target="_blank">System.Drawing.Icon</a><br />An System.Drawing.Icon object.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Bit depth of the icon.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/wkat843k" target="_blank">Icon</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
This method takes into account the PNG header. If the icon has multiple variations, this method returns the bit depth of the first variation.

## See Also


#### Reference
<a href="T_Vanara_Extensions_IconExtension">IconExtension Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />