# IPAddressBox.WmReflectNotify Method 
 

Processes reflected notification messages.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
protected virtual bool WmReflectNotify(
	ref Message m
)
```

**VB**<br />
``` VB
Protected Overridable Function WmReflectNotify ( 
	ByRef m As Message
) As Boolean
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Controls/IPAddressBox.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>m</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/wka5e5ys" target="_blank">System.Windows.Forms.Message</a><br />The Windows <a href="http://msdn2.microsoft.com/en-us/library/wka5e5ys" target="_blank">Message</a> to process.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if message handled; otherwise `false`.

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_IPAddressBox">IPAddressBox Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />