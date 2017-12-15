# CustomComboBox.MaxDropDownItems Property 
 

Gets or sets the maximum number of items to be shown in the drop-down portion of the <a href="http://msdn2.microsoft.com/en-us/library/t14e0ws8" target="_blank">ComboBox</a>.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public int MaxDropDownItems { get; set; }
```

**VB**<br />
``` VB
Public Property MaxDropDownItems As Integer
	Get
	Set
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Controls/CustomComboBox.cs" title="View the source code">View Source</a><br />

#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The maximum number of items of in the drop-down portion. The minimum for this property is 1 and the maximum is 100.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>The maximum number is set less than one or greater than 100.</td></tr></table>

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_CustomComboBox">CustomComboBox Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />