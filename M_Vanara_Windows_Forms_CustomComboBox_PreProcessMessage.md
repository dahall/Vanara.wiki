# CustomComboBox.PreProcessMessage Method 
 

Preprocesses keyboard or input messages within the message loop before they are dispatched.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public override bool PreProcessMessage(
	ref Message m
)
```

**VB**<br />
``` VB
Public Overrides Function PreProcessMessage ( 
	ByRef m As Message
) As Boolean
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Controls/CustomComboBox.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>m</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/wka5e5ys" target="_blank">System.Windows.Forms.Message</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/wka5e5ys" target="_blank">Message</a>, passed by reference, that represents the message to process. The possible values are WM_KEYDOWN, WM_SYSKEYDOWN, WM_CHAR, and WM_SYSCHAR.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the message was processed by the control; otherwise, `false`.

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_CustomComboBox">CustomComboBox Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />