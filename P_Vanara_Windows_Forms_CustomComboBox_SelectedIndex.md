# CustomComboBox.SelectedIndex Property 
 

Gets or sets the index specifying the currently selected item.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public int SelectedIndex { get; set; }
```

**VB**<br />
``` VB
Public Property SelectedIndex As Integer
	Get
	Set
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Controls/CustomComboBox.cs" title="View the source code">View Source</a><br />

#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />A zero-based index of the currently selected item. A value of negative one (-1) is returned if no item is selected.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>The specified index is less than or equal to -2. -or- The specified index is greater than or equal to the number of items in the combo box.</td></tr></table>

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_CustomComboBox">CustomComboBox Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />