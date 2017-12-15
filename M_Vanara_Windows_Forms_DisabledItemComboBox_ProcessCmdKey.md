# DisabledItemComboBox.ProcessCmdKey Method 
 

Processes a command key.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
protected override bool ProcessCmdKey(
	ref Message msg,
	Keys keyData
)
```

**VB**<br />
``` VB
Protected Overrides Function ProcessCmdKey ( 
	ByRef msg As Message,
	keyData As Keys
) As Boolean
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Controls/DisabledItemComboBox.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>msg</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/wka5e5ys" target="_blank">System.Windows.Forms.Message</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/wka5e5ys" target="_blank">Message</a>, passed by reference, that represents the window message to process.</dd><dt>keyData</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/xy8ebtbf" target="_blank">System.Windows.Forms.Keys</a><br />One of the <a href="http://msdn2.microsoft.com/en-us/library/xy8ebtbf" target="_blank">Keys</a> values that represents the key to process.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the character was processed by the control; otherwise, false.

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_DisabledItemComboBox">DisabledItemComboBox Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />