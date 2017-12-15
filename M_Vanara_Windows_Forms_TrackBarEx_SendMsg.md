# TrackBarEx.SendMsg Method 
 

Sends the supplied message and parameters to the underlying TRACKBAR system control.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
protected IntPtr SendMsg(
	TrackBarMessage msg,
	int wParam = 0,
	int lParam = 0
)
```

**VB**<br />
``` VB
Protected Function SendMsg ( 
	msg As TrackBarMessage,
	Optional wParam As Integer = 0,
	Optional lParam As Integer = 0
) As IntPtr
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Controls/TrackBarEx.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>msg</dt><dd>Type: TrackBarMessage<br />The Windows message identifier.</dd><dt>wParam (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The wParam.</dd><dt>lParam (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The lParam.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a><br />The result value defined for the message.

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_TrackBarEx">TrackBarEx Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />