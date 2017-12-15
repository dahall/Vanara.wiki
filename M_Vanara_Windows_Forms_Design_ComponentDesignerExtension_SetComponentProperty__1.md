# ComponentDesignerExtension.SetComponentProperty(*T*) Method 
 

Sets a property on the component behind a designer.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms_Design">Vanara.Windows.Forms.Design</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static void SetComponentProperty<T>(
	this ComponentDesigner d,
	string propName,
	T value
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub SetComponentProperty(Of T) ( 
	d As ComponentDesigner,
	propName As String,
	value As T
)
```


#### Parameters
&nbsp;<dl><dt>d</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/72ea7ss5" target="_blank">System.ComponentModel.Design.ComponentDesigner</a><br />\[Missing <param name="d"/> documentation for "M:Vanara.Windows.Forms.Design.ComponentDesignerExtension.SetComponentProperty``1(System.ComponentModel.Design.ComponentDesigner,System.String,``0)"\]</dd><dt>propName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the property to set. If this value is null, the default property for the object is used. This method will not set the property if the property type does not match *T*, if the property is read-only, or if the property is not browsable.</dd><dt>value</dt><dd>Type: *T*<br />The value to assign to the property.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the property value.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/72ea7ss5" target="_blank">ComponentDesigner</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_Design_ComponentDesignerExtension">ComponentDesignerExtension Class</a><br /><a href="N_Vanara_Windows_Forms_Design">Vanara.Windows.Forms.Design Namespace</a><br />