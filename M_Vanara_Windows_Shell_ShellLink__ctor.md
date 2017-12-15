# ShellLink Constructor 
 

Initializes a new instance of the <a href="T_Vanara_Windows_Shell_ShellLink">ShellLink</a> class, which acts as a wrapper for a .lnk file.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Shell">Vanara.Windows.Shell</a><br />**Assembly:**&nbsp;Vanara.Windows.Shell (in Vanara.Windows.Shell.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public ShellLink(
	string linkFile,
	IWin32Window window = null,
	LinkResolution resolveFlags = LinkResolution.None|LinkResolution.NoUI|LinkResolution.AnyMatch,
	ushort timeOut = 1
)
```

**VB**<br />
``` VB
Public Sub New ( 
	linkFile As String,
	Optional window As IWin32Window = Nothing,
	Optional resolveFlags As LinkResolution = LinkResolution.None Or LinkResolution.NoUI Or LinkResolution.AnyMatch,
	Optional timeOut As UShort = 1
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Windows.Shell/ShellLink.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>linkFile</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The shortcut file (.lnk) to load.</dd><dt>window (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/215475ec" target="_blank">System.Windows.Forms.IWin32Window</a><br />The window that the Shell will use as the parent for a dialog box. The Shell displays the dialog box if it needs to prompt the user for more information while resolving a Shell link.</dd><dt>resolveFlags (Optional)</dt><dd>Type: <a href="T_Vanara_Windows_Shell_LinkResolution">Vanara.Windows.Shell.LinkResolution</a><br />The resolve flags.</dd><dt>timeOut (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The time out.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>linkFile</td></tr></table>

## See Also


#### Reference
<a href="T_Vanara_Windows_Shell_ShellLink">ShellLink Class</a><br /><a href="N_Vanara_Windows_Shell">Vanara.Windows.Shell Namespace</a><br />