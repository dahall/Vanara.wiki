# SplitButton.SplitMenuEventArgs.DrawArea Property 
 

Represents the bounding box of the clicked button.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public Rectangle DrawArea { get; set; }
```

**VB**<br />
``` VB
Public Property DrawArea As Rectangle
	Get
	Set
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Controls/SplitButton.cs" title="View the source code">View Source</a><br />

#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">Rectangle</a>

## Remarks
A menu should be opened, with top-left coordinates in the left-bottom point of the rectangle and with width equal (or greater) than the width of the rectangle.

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_SplitButton_SplitMenuEventArgs">SplitButton.SplitMenuEventArgs Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />