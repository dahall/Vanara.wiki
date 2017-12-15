# DisabledItemComboBox.PaintControl Method 
 

Paints the control.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
protected virtual void PaintControl(
	Graphics dc,
	Rectangle bounds,
	ComboBoxState state,
	int data
)
```

**VB**<br />
``` VB
Protected Overridable Sub PaintControl ( 
	dc As Graphics,
	bounds As Rectangle,
	state As ComboBoxState,
	data As Integer
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Controls/DisabledItemComboBox.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>dc</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ac148eb3" target="_blank">System.Drawing.Graphics</a><br />The dc.</dd><dt>bounds</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">System.Drawing.Rectangle</a><br />The bounds.</dd><dt>state</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dxf5s3f4" target="_blank">System.Windows.Forms.VisualStyles.ComboBoxState</a><br />State of the current.</dd><dt>data</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The data.</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_DisabledItemComboBox">DisabledItemComboBox Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />