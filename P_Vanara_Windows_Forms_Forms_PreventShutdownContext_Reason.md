# PreventShutdownContext.Reason Property 
 

The reason the application must block system shutdown. Because users are typically in a hurry when shutting down the system, they may spend only a few seconds looking at the shutdown reasons that are displayed by the system. Therefore, it is important that your reason strings are short and clear.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms_Forms">Vanara.Windows.Forms.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public string Reason { get; set; }
```

**VB**<br />
``` VB
Public Property Reason As String
	Get
	Set
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Contexts/PreventShutdownContext.cs" title="View the source code">View Source</a><br />

#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The reason string.

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_Forms_PreventShutdownContext">PreventShutdownContext Class</a><br /><a href="N_Vanara_Windows_Forms_Forms">Vanara.Windows.Forms.Forms Namespace</a><br />