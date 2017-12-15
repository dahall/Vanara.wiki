# TaskDialog.EnableHyperlinks Property 
 

Enables hyper-link processing for the strings specified in the Content, ExpandedInformation and FooterText members. When enabled, these members may be strings that contain hyper-links in the form: Hyper-link Text. WARNING: Enabling hyper-links when using content from an unsafe source may cause security vulnerabilities. Note: Task Dialog will not actually execute any hyper-links. Hyper-link execution must be handled in the callback function specified by Callback member.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public bool EnableHyperlinks { get; set; }
```

**VB**<br />
``` VB
Public Property EnableHyperlinks As Boolean
	Get
	Set
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Dialogs/TaskDialog/TaskDialog.cs" title="View the source code">View Source</a><br />

#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## See Also


#### Reference
<a href="T_Vanara_Windows_Forms_TaskDialog">TaskDialog Class</a><br /><a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />