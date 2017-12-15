# DesktopWindowManager.CloakingSource Enumeration
 

Use with GetWindowAttr and WindowAttribute.Cloaked. If the window is cloaked, provides one of the following values explaining why.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum CloakingSource
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration CloakingSource
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/DesktopWindowManager.cs" title="View the source code">View Source</a><br />

## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Vanara.Windows.Forms.DesktopWindowManager.CloakingSource.App">**App**</td><td>1</td><td>The window was cloaked by its owner application.</td></tr><tr><td /><td target="F:Vanara.Windows.Forms.DesktopWindowManager.CloakingSource.Shell">**Shell**</td><td>2</td><td>The window was cloaked by the Shell.</td></tr><tr><td /><td target="F:Vanara.Windows.Forms.DesktopWindowManager.CloakingSource.Inherited">**Inherited**</td><td>4</td><td>The cloak value was inherited from its owner window.</td></tr></table>

## See Also


#### Reference
<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />