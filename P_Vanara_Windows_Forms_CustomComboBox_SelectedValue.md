# CustomComboBox.SelectedValue Property 
 

Gets or sets the value of the member property specified by the <a href="http://msdn2.microsoft.com/en-us/library/d0e11402" target="_blank">ValueMember</a> property.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public Object SelectedValue { get; set; }
```

**VB**<br />
``` VB
Public Property SelectedValue As Object
	Get
	Set
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Controls/CustomComboBox.cs" title="View the source code">View Source</a><br />

#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br />

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br />An object containing the value of the member of the data source specified by the <a href="http://msdn2.microsoft.com/en-us/library/d0e11402" target="_blank">ValueMember</a> property.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>The assigned value is null or the empty string ("").</td></tr></table>

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_CustomComboBox">CustomComboBox Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />