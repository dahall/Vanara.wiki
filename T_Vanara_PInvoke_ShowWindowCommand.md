# ShowWindowCommand Enumeration
 

The flags that specify how an application is to be displayed when it is opened.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public enum ShowWindowCommand
```

**VB**<br />
``` VB
Public Enumeration ShowWindowCommand
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinUser/ShowWindowCommand.cs" title="View the source code">View Source</a><br />

## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Vanara.PInvoke.ShowWindowCommand.SW_HIDE">**SW_HIDE**</td><td>0</td><td>Hides the window and activates another window.</td></tr><tr><td /><td target="F:Vanara.PInvoke.ShowWindowCommand.SW_SHOWNORMAL">**SW_SHOWNORMAL**</td><td>1</td><td>Activates and displays a window. If the window is minimized or maximized, Windows restores it to its original size and position. An application should specify this flag when displaying the window for the first time.</td></tr><tr><td /><td target="F:Vanara.PInvoke.ShowWindowCommand.SW_NORMAL">**SW_NORMAL**</td><td>1</td><td>Activates and displays a window. If the window is minimized or maximized, Windows restores it to its original size and position. An application should specify this flag when displaying the window for the first time.</td></tr><tr><td /><td target="F:Vanara.PInvoke.ShowWindowCommand.SW_SHOWMINIMIZED">**SW_SHOWMINIMIZED**</td><td>2</td><td>Activates the window and displays it as a minimized window.</td></tr><tr><td /><td target="F:Vanara.PInvoke.ShowWindowCommand.SW_SHOWMAXIMIZED">**SW_SHOWMAXIMIZED**</td><td>3</td><td>Activates the window and displays it as a maximized window.</td></tr><tr><td /><td target="F:Vanara.PInvoke.ShowWindowCommand.SW_MAXIMIZE">**SW_MAXIMIZE**</td><td>3</td><td>Maximizes the specified window.</td></tr><tr><td /><td target="F:Vanara.PInvoke.ShowWindowCommand.SW_SHOWNOACTIVATE">**SW_SHOWNOACTIVATE**</td><td>4</td><td>Displays a window in its most recent size and position. The active window remains active.</td></tr><tr><td /><td target="F:Vanara.PInvoke.ShowWindowCommand.SW_SHOW">**SW_SHOW**</td><td>5</td><td>Activates the window and displays it in its current size and position.</td></tr><tr><td /><td target="F:Vanara.PInvoke.ShowWindowCommand.SW_MINIMIZE">**SW_MINIMIZE**</td><td>6</td><td>Minimizes the specified window and activates the next top-level window in the z-order.</td></tr><tr><td /><td target="F:Vanara.PInvoke.ShowWindowCommand.SW_SHOWMINNOACTIVE">**SW_SHOWMINNOACTIVE**</td><td>7</td><td>Displays the window as a minimized window. The active window remains active.</td></tr><tr><td /><td target="F:Vanara.PInvoke.ShowWindowCommand.SW_SHOWNA">**SW_SHOWNA**</td><td>8</td><td>Displays the window in its current state. The active window remains active.</td></tr><tr><td /><td target="F:Vanara.PInvoke.ShowWindowCommand.SW_RESTORE">**SW_RESTORE**</td><td>9</td><td>Activates and displays the window. If the window is minimized or maximized, Windows restores it to its original size and position. An application should specify this flag when restoring a minimized window.</td></tr><tr><td /><td target="F:Vanara.PInvoke.ShowWindowCommand.SW_SHOWDEFAULT">**SW_SHOWDEFAULT**</td><td>10</td><td>Sets the show state based on the SW_ flag specified in the STARTUPINFO structure passed to the CreateProcess function by the program that started the application. An application should call ShowWindow with this flag to set the initial show state of its main window.</td></tr><tr><td /><td target="F:Vanara.PInvoke.ShowWindowCommand.SW_FORCEMINIMIZE">**SW_FORCEMINIMIZE**</td><td>11</td><td>Minimizes a window, even if the thread that owns the window is not responding. This flag should only be used when minimizing windows from a different thread.</td></tr></table>

## See Also


#### Reference
<a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />