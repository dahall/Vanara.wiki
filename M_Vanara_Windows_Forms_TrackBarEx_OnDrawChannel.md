# TrackBarEx.OnDrawChannel Method 
 

Raises the [E:DrawChannel] event.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
protected virtual bool OnDrawChannel(
	PaintEventArgs pe
)
```

**VB**<br />
``` VB
Protected Overridable Function OnDrawChannel ( 
	pe As PaintEventArgs
) As Boolean
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Controls/TrackBarEx.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>pe</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/1yfbfys7" target="_blank">System.Windows.Forms.PaintEventArgs</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/1yfbfys7" target="_blank">PaintEventArgs</a> instance containing the event data.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />If overwritten, the method should return `true` to indicate that all drawing has been done by the method and the system should not draw this item. If this method returns `false`, the system will draw the item.

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_TrackBarEx">TrackBarEx Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />