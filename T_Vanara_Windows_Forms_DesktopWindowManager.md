# DesktopWindowManager Class
 

Main DWM class, provides glass sheet effect and blur behind.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Vanara.Windows.Forms.DesktopWindowManager<br />
**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static class DesktopWindowManager
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public NotInheritable Class DesktopWindowManager
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/DesktopWindowManager.cs" title="View the source code">View Source</a><br />
The DesktopWindowManager type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Vanara_Windows_Forms_DesktopWindowManager_CompositionColor">CompositionColor</a></td><td>
Gets or sets the current color used for Desktop Window Manager (DWM) glass composition. This value is based on the current color scheme and can be modified by the user.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Vanara_Windows_Forms_DesktopWindowManager_CompositionEnabled">CompositionEnabled</a></td><td>
Gets or sets a value indicating whether composition (Windows Aero) is enabled.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Vanara_Windows_Forms_DesktopWindowManager_CompositionSupported">CompositionSupported</a></td><td>
Gets or sets a value indicating whether composition (Windows Aero) is supported.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Vanara_Windows_Forms_DesktopWindowManager_TransparencyEnabled">TransparencyEnabled</a></td><td>
Gets or sets a value that indicates whether the <a href="P_Vanara_Windows_Forms_DesktopWindowManager_CompositionColor">CompositionColor</a> is transparent.</td></tr></table>&nbsp;
<a href="#desktopwindowmanager-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Windows_Forms_DesktopWindowManager_EnableBlurBehind">EnableBlurBehind(IWin32Window, Boolean)</a></td><td>
Enable the Aero "Blur Behind" effect on the whole client area. Background must be black.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Windows_Forms_DesktopWindowManager_EnableBlurBehind_1">EnableBlurBehind(IWin32Window, Graphics, Region, Boolean, Boolean)</a></td><td>
Enable the Aero "Blur Behind" effect on a specific region of a drawing area. Background must be black.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Windows_Forms_DesktopWindowManager_EnableComposition">EnableComposition</a></td><td>
Enables or disables Desktop Window Manager (DWM) composition.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Windows_Forms_DesktopWindowManager_ExcludeChildFromGlass">ExcludeChildFromGlass</a></td><td>
Excludes the specified child control from the glass effect.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Windows_Forms_DesktopWindowManager_ExtendFrameIntoClientArea">ExtendFrameIntoClientArea</a></td><td>
Extends the window frame beyond the client area.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Windows_Forms_DesktopWindowManager_GetWindowAttribute__1">GetWindowAttribute(T)</a></td><td>
Gets the specified window attribute from the Desktop Window Manager (DWM).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Windows_Forms_DesktopWindowManager_IsCompositionEnabled">IsCompositionEnabled</a></td><td>
Indicates whether Desktop Window Manager (DWM) composition is enabled.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Windows_Forms_DesktopWindowManager_SetWindowAttribute__1">SetWindowAttribute(T)</a></td><td>
Sets the specified window attribute through the Desktop Window Manager (DWM).</td></tr></table>&nbsp;
<a href="#desktopwindowmanager-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_Vanara_Windows_Forms_DesktopWindowManager_ColorizationColorChanged">ColorizationColorChanged</a></td><td>
Occurs when the colorization color has changed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_Vanara_Windows_Forms_DesktopWindowManager_CompositionChanged">CompositionChanged</a></td><td>
Occurs when the desktop window composition has been enabled or disabled.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_Vanara_Windows_Forms_DesktopWindowManager_NonClientRenderingChanged">NonClientRenderingChanged</a></td><td>
Occurs when the non-client area rendering policy has changed.</td></tr></table>&nbsp;
<a href="#desktopwindowmanager-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />