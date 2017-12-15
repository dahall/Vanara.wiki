# DesktopWindowManager.GetWindowAttr Enumeration
 

Window attribute to get through the DesktopWindowManager.GetWindowAttr methods.

**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public enum GetWindowAttr
```

**VB**<br />
``` VB
Public Enumeration GetWindowAttr
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/DesktopWindowManager.cs" title="View the source code">View Source</a><br />

## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Vanara.Windows.Forms.DesktopWindowManager.GetWindowAttr.None">**None**</td><td>0</td><td>No attribute.</td></tr><tr><td /><td target="F:Vanara.Windows.Forms.DesktopWindowManager.GetWindowAttr.NonClientRenderingEnabled">**NonClientRenderingEnabled**</td><td>1</td><td>Gets whether non-client rendering is enabled. The retrieved value is of type bool. True if non-client rendering is enabled; otherwise, False.</td></tr><tr><td /><td target="F:Vanara.Windows.Forms.DesktopWindowManager.GetWindowAttr.CaptionButtonBounds">**CaptionButtonBounds**</td><td>5</td><td>Gets the bounds of the caption button area in the window-relative space. The retrieved value is of type RECT.</td></tr><tr><td /><td target="F:Vanara.Windows.Forms.DesktopWindowManager.GetWindowAttr.ExtendedFrameBounds">**ExtendedFrameBounds**</td><td>9</td><td>Gets the extended frame bounds rectangle in screen space. The retrieved value is of type RECT.</td></tr><tr><td /><td target="F:Vanara.Windows.Forms.DesktopWindowManager.GetWindowAttr.Cloaked">**Cloaked**</td><td>14</td><td>Win8+. Get CloakingSource flags explaining why a window is cloaked.</td></tr></table>

## See Also


#### Reference
<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />