# TrackBarEx.SetBoundsCore Method 
 

Overrides Control.setBoundsCore to enforce autoSize.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
protected override void SetBoundsCore(
	int x,
	int y,
	int width,
	int height,
	BoundsSpecified specified
)
```

**VB**<br />
``` VB
Protected Overrides Sub SetBoundsCore ( 
	x As Integer,
	y As Integer,
	width As Integer,
	height As Integer,
	specified As BoundsSpecified
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Controls/TrackBarEx.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>x</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The new <a href="http://msdn2.microsoft.com/en-us/library/0s123c17" target="_blank">Left</a> property value of the control.</dd><dt>y</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The new <a href="http://msdn2.microsoft.com/en-us/library/szscbz0c" target="_blank">Top</a> property value of the control.</dd><dt>width</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The new <a href="http://msdn2.microsoft.com/en-us/library/bk74axfh" target="_blank">Width</a> property value of the control.</dd><dt>height</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The new <a href="http://msdn2.microsoft.com/en-us/library/k9w3e9xh" target="_blank">Height</a> property value of the control.</dd><dt>specified</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cdck12k0" target="_blank">System.Windows.Forms.BoundsSpecified</a><br />A bitwise combination of the <a href="http://msdn2.microsoft.com/en-us/library/cdck12k0" target="_blank">BoundsSpecified</a> values.</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_TrackBarEx">TrackBarEx Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />