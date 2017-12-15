# PreventShutdownContext Constructor 
 

Initializes a new instance of the <a href="T_Vanara_Windows_Forms_Forms_PreventShutdownContext">PreventShutdownContext</a> class.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms_Forms">Vanara.Windows.Forms.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public PreventShutdownContext(
	Control window,
	string reason
)
```

**VB**<br />
``` VB
Public Sub New ( 
	window As Control,
	reason As String
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Contexts/PreventShutdownContext.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>window</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/36cd312w" target="_blank">System.Windows.Forms.Control</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/w4bcxb43" target="_blank">Form</a> or <a href="http://msdn2.microsoft.com/en-us/library/36cd312w" target="_blank">Control</a> that contains a valid window handle.</dd><dt>reason</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The reason the application must block system shutdown. Because users are typically in a hurry when shutting down the system, they may spend only a few seconds looking at the shutdown reasons that are displayed by the system. Therefore, it is important that your reason strings are short and clear.</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_Forms_PreventShutdownContext">PreventShutdownContext Class</a><br /><a href="N_Vanara_Windows_Forms_Forms">Vanara.Windows.Forms.Forms Namespace</a><br />