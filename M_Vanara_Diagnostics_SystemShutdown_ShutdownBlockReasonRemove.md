# SystemShutdown.ShutdownBlockReasonRemove Method 
 

Indicates that the system can be shut down and frees the reason string.

**Namespace:**&nbsp;<a href="N_Vanara_Diagnostics">Vanara.Diagnostics</a><br />**Assembly:**&nbsp;Vanara.UI (in Vanara.UI.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public static bool ShutdownBlockReasonRemove(
	this Form form
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function ShutdownBlockReasonRemove ( 
	form As Form
) As Boolean
```

<a href="https://github.com/dahall/Vanara/blob/master/src/UI/Diagnostics/SystemShutdown.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>form</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/w4bcxb43" target="_blank">System.Windows.Forms.Form</a><br />A top level <a href="http://msdn2.microsoft.com/en-us/library/w4bcxb43" target="_blank">Form</a> instance.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />If the call succeeds, the return value is nonzero. If the call fails, the return value is zero. To get extended error information, call GetLastError.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/w4bcxb43" target="_blank">Form</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Vanara_Diagnostics_SystemShutdown">SystemShutdown Class</a><br /><a href="N_Vanara_Diagnostics">Vanara.Diagnostics Namespace</a><br />