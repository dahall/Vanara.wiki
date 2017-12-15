# IPAddressBox.SetFieldRange Method 
 

Sets the valid range for the specified field in the IP address control.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public bool SetFieldRange(
	int field,
	byte minValue,
	byte maxValue
)
```

**VB**<br />
``` VB
Public Function SetFieldRange ( 
	field As Integer,
	minValue As Byte,
	maxValue As Byte
) As Boolean
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Controls/IPAddressBox.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>field</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />A zero-based field index to which the range will be applied.</dd><dt>minValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The lower limit of the range (inclusive).</dd><dt>maxValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The upper limit of the range (inclusive).</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:Vanara.Windows.Forms.IPAddressBox.SetFieldRange(System.Int32,System.Byte,System.Byte)"\]

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>field - Field must be a value from 0 to 3.</td></tr></table>

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_IPAddressBox">IPAddressBox Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />