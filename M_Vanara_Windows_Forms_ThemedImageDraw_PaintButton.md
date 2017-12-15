# ThemedImageDraw.PaintButton Method 
 

Primary function for painting the button. This method should be overridden instead of OnPaint.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
protected virtual void PaintButton(
	Graphics graphics,
	Rectangle bounds,
	int currentstate
)
```

**VB**<br />
``` VB
Protected Overridable Sub PaintButton ( 
	graphics As Graphics,
	bounds As Rectangle,
	currentstate As Integer
)
```


#### Parameters
&nbsp;<dl><dt>graphics</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ac148eb3" target="_blank">System.Drawing.Graphics</a><br />The graphics.</dd><dt>bounds</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">System.Drawing.Rectangle</a><br />The bounds.</dd><dt>currentstate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The translated current state of the control.</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_ThemedImageDraw">ThemedImageDraw Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />