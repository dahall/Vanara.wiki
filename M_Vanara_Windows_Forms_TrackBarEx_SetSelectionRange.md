# TrackBarEx.SetSelectionRange Method 
 

Sets the starting and ending positions for the available selection range in a trackbar.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public void SetSelectionRange(
	int rangeMin,
	int rangeMax,
	bool redrawAll = true
)
```

**VB**<br />
``` VB
Public Sub SetSelectionRange ( 
	rangeMin As Integer,
	rangeMax As Integer,
	Optional redrawAll As Boolean = true
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Controls/TrackBarEx.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>rangeMin</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The starting logical position for the selection range.</dd><dt>rangeMax</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The ending logical position for the selection range.</dd><dt>redrawAll (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If this parameter is TRUE, the trackbar is redrawn after the selection range is set. If this parameter is FALSE, the message sets the selection range but does not redraw the trackbar.</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_TrackBarEx">TrackBarEx Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />