# CustomComboBox.ValueMember Property 
 

Gets or sets the property to use as the actual value for the items in the <a href="http://msdn2.microsoft.com/en-us/library/1818w7we" target="_blank">ListControl</a>.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public string ValueMember { get; set; }
```

**VB**<br />
``` VB
Public Property ValueMember As String
	Get
	Set
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Controls/CustomComboBox.cs" title="View the source code">View Source</a><br />

#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> representing the name of an object property that is contained in the collection specified by the <a href="http://msdn2.microsoft.com/en-us/library/ss3wzcew" target="_blank">DataSource</a> property. The default is an empty string ("").

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>The specified property cannot be found on the object specified by the <a href="http://msdn2.microsoft.com/en-us/library/ss3wzcew" target="_blank">DataSource</a> property.</td></tr></table>

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_CustomComboBox">CustomComboBox Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />