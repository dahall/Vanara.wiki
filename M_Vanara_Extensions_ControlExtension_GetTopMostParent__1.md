# ControlExtension.GetTopMostParent(*T*) Method 
 

Gets the top-most control in the list of parents of type `T`.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static T GetTopMostParent<T>(
	this Control ctrl
)
where T : new(), Control

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetTopMostParent(Of T As {New, Control}) ( 
	ctrl As Control
) As T
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Extensions/ControlExtension.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>ctrl</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/36cd312w" target="_blank">System.Windows.Forms.Control</a><br />This control.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The <a href="http://msdn2.microsoft.com/en-us/library/36cd312w" target="_blank">Control</a> based <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the parent control to retrieve.</dd></dl>

#### Return Value
Type: *T*<br />The top-most parent control matching T or null if not found.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/36cd312w" target="_blank">Control</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Vanara_Extensions_ControlExtension">ControlExtension Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />