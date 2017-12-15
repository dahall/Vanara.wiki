# CustomDrawBase.ProcessMnemonic Method 
 

Processes a mnemonic character.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
protected override bool ProcessMnemonic(
	char charCode
)
```

**VB**<br />
``` VB
Protected Overrides Function ProcessMnemonic ( 
	charCode As Char
) As Boolean
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Controls/CustomDrawBase.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>charCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a><br />The character to process.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the character was processed as a mnemonic by the control; otherwise, false.

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_CustomDrawBase">CustomDrawBase Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />