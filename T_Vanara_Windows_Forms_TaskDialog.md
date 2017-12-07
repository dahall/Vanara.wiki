# TaskDialog Class
 

A Task Dialog. This is like a MessageBox but with many more features. For Windows version prior to Vista, an emulated version of the system dialog is displayed.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">System.ComponentModel.Component</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/54yt69tx" target="_blank">System.Windows.Forms.CommonDialog</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Vanara.Windows.Forms.TaskDialog<br />
**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.UI (in Vanara.UI.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public class TaskDialog : CommonDialog, IWin32Window
```

**VB**<br />
``` VB
Public Class TaskDialog
	Inherits CommonDialog
	Implements IWin32Window
```

<a href="https://github.com/dahall/Vanara/blob/master/src/UI/Controls/TaskDialog.cs" title="View the source code">View Source</a><br />
The TaskDialog type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Forms_TaskDialog__ctor">TaskDialog</a></td><td>
Initializes a new instance of the TaskDialog class.</td></tr></table>&nbsp;
<a href="#taskdialog-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_AllowDialogCancellation">AllowDialogCancellation</a></td><td>
Indicates that the dialog should be able to be closed using Alt-F4, Escape and the title bar’s close button even if no cancel button is specified in either the CommonButtons or Buttons members.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_ButtonDisplay">ButtonDisplay</a></td><td>
Gets or sets the placement of buttons added to the <a href="P_Vanara_Windows_Forms_TaskDialog_Buttons">Buttons</a> collection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_Buttons">Buttons</a></td><td>
Specifies the custom push buttons to display in the dialog. Use CommonButtons member for common buttons; OK, Yes, No, Retry and Cancel, and Buttons when you want different text on the push buttons.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_CallbackTimer">CallbackTimer</a></td><td>
Indicates that the TaskDialog’s callback should be called approximately every 200 milliseconds.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_CanBeMinimized">CanBeMinimized</a></td><td>
Indicates that the TaskDialog can be minimized. Works only if there if parent window is null. Will enable cancellation also.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_CanRaiseEvents">CanRaiseEvents</a></td><td>
Gets or sets a value indicating whether this instance can raise events.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/w2kf6w79" target="_blank">Component.CanRaiseEvents</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_CollapsedControlText">CollapsedControlText</a></td><td>
The string to be used to label the button for expanding the expanded information. This member is ignored when the ExpandedInformation member is null. If this member is null and the ExpandedControlText is specified, then the ExpandedControlText value will be used for this member as well.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_CommonButtons">CommonButtons</a></td><td>
Specifies the push buttons displayed in the dialog box. This parameter may be a combination of otherFlags. If no common buttons are specified and no custom buttons are specified using the Buttons member, the dialog box will contain the OK button by default.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3c1xtx35" target="_blank">Container</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/z7xdfy67" target="_blank">IContainer</a> that contains the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_Content">Content</a></td><td>
The string to be used for the dialog’s primary content. If the EnableHyperlinks member is true, then this string may contain hyper-links in the form: Hyper-link Text. WARNING: Enabling hyper-links when using content from an unsafe source may cause security vulnerabilities.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_CustomFooterIcon">CustomFooterIcon</a></td><td>
Specifies a custom icon for the icon to be displayed in the footer area of the dialog box. If this is set to none and the CustomFooterIcon member is null then no footer icon will be displayed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_CustomMainIcon">CustomMainIcon</a></td><td>
Specifies a custom in icon for the main icon in the dialog. If this is set to none and the CustomMainIcon member is null then no main icon will be displayed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_DefaultButton">DefaultButton</a></td><td>
Indicates the default button for the dialog. This may be any of the values specified in ButtonId members of one of the TaskDialogButton structures in the Buttons array, or one a DialogResult value that corresponds to a buttons specified in the CommonButtons Member. If this member is zero or its value does not correspond to any button ID in the dialog, then the first button in the dialog will be the default.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_DefaultRadioButton">DefaultRadioButton</a></td><td>
Indicates the default radio button for the dialog. This may be any of the values specified in ButtonId members of one of the TaskDialogButton structures in the RadioButtons array. If this member is zero or its value does not correspond to any radio button ID in the dialog, then the first button in RadioButtons will be the default. The property NoDefaultRadioButton can be set to have no default.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c58hb4bw" target="_blank">DesignMode</a></td><td>
Gets a value that indicates whether the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> is currently in design mode.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_EnableHyperlinks">EnableHyperlinks</a></td><td>
Enables hyper-link processing for the strings specified in the Content, ExpandedInformation and FooterText members. When enabled, these members may be strings that contain hyper-links in the form: Hyper-link Text. WARNING: Enabling hyper-links when using content from an unsafe source may cause security vulnerabilities. Note: Task Dialog will not actually execute any hyper-links. Hyper-link execution must be handled in the callback function specified by Callback member.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/xe4ht2sc" target="_blank">Events</a></td><td>
Gets the list of event handlers that are attached to this <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_ExpandedByDefault">ExpandedByDefault</a></td><td>
Indicates that the string specified by the ExpandedInformation member should be displayed when the dialog is initially displayed. This flag is ignored if the ExpandedInformation member is null.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_ExpandedControlText">ExpandedControlText</a></td><td>
The string to be used to label the button for collapsing the expanded information. This member is ignored when the ExpandedInformation member is null. If this member is null and the CollapsedControlText is specified, then the CollapsedControlText value will be used for this member as well.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_ExpandedInformation">ExpandedInformation</a></td><td>
The string to be used for displaying additional information. The additional information is displayed either immediately below the content or below the footer text depending on whether the ExpandFooterArea member is true. If the EnameHyperlinks member is true, then this string may contain hyper-links in the form: Hyper-link Text. WARNING: Enabling hyper-links when using content from an unsafe source may cause security vulnerabilities.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_ExpandFooterArea">ExpandFooterArea</a></td><td>
Indicates that the string specified by the ExpandedInformation member should be displayed at the bottom of the dialog’s footer area instead of immediately after the dialog’s content. This flag is ignored if the ExpandedInformation member is null.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_Footer">Footer</a></td><td>
The string to be used in the footer area of the dialog box. If the EnableHyperlinks member is true, then this string may contain hyper-links in the form: Hyper-link Text. WARNING: Enabling hyper-links when using content from an unsafe source may cause security vulnerabilities.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_FooterIcon">FooterIcon</a></td><td>
Specifies a built in icon for the icon to be displayed in the footer area of the dialog box. If this is set to none and the CustomFooterIcon member is null then no footer icon will be displayed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_FooterIconImage">FooterIconImage</a></td><td>
Gets the image for the configured footer icon.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_MainIcon">MainIcon</a></td><td>
Specifies a built in icon for the main icon in the dialog. If this is set to none and the CustomMainIcon is null then no main icon will be displayed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_MainIconImage">MainIconImage</a></td><td>
Gets the image for the configured main icon.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_MainInstruction">MainInstruction</a></td><td>
The string to be used for the main instruction.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_NoDefaultRadioButton">NoDefaultRadioButton</a></td><td>
Indicates that the TaskDialog should have no default radio button.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_PositionRelativeToWindow">PositionRelativeToWindow</a></td><td>
Indicates that the TaskDialog should be positioned (centered) relative to the owner window passed when calling Show. If not set (or no owner window is passed), the TaskDialog is positioned (centered) relative to the monitor.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_ProgressBar">ProgressBar</a></td><td>
The progress bar for the TaskDialog. This will only be visible if the <a href="P_Vanara_Windows_Forms_TaskDialog_TaskDialogProgressBar_Visible">Visible</a> property is set to `true`.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_RadioButtons">RadioButtons</a></td><td>
Specifies the radio buttons to display in the dialog.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_Result">Result</a></td><td>
Gets the full set of results for the last showing of the TaskDialog.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_RightToLeftLayout">RightToLeftLayout</a></td><td>
Indicates that the TaskDialog should have right to left layout.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/1fycyexx" target="_blank">Site</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/bafktt51" target="_blank">ISite</a> of the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_SizeToContent">SizeToContent</a></td><td>
Indicates that the width of the task dialog is determined by the width of its content area. This flag is ignored if <a href="P_Vanara_Windows_Forms_TaskDialog_Width">Width</a> is not set to 0.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/49es466b" target="_blank">Tag</a></td><td>
Gets or sets an object that contains data about the control.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/54yt69tx" target="_blank">CommonDialog</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_TopMost">TopMost</a></td><td>
Gets or sets a value indicating whether the form should be displayed as a topmost form.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_VerificationFlagChecked">VerificationFlagChecked</a></td><td>
Indicates that the verification checkbox in the dialog should be checked when the dialog is initially displayed. This flag is ignored if the VerificationText parameter is null.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_VerificationText">VerificationText</a></td><td>
The string to be used to label the verification checkbox. If this member is null, the verification checkbox is not displayed in the dialog box.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_Width">Width</a></td><td>
width of the Task Dialog's client area in DLU's. If 0, Task Dialog will calculate the ideal width.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_TaskDialog_WindowTitle">WindowTitle</a></td><td>
The string to be used for the dialog box title. If this parameter is NULL, the filename of the executable program is used.</td></tr></table>&nbsp;
<a href="#taskdialog-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2ch65xad" target="_blank">CreateObjRef</a></td><td>
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3cc9y48w" target="_blank">Dispose()</a></td><td>
Releases all resources used by the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/d9yzd5cx" target="_blank">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> and optionally releases the managed resources.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/az5741fh" target="_blank">Finalize</a></td><td>
Releases unmanaged resources and performs other cleanup operations before the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c6y7316f" target="_blank">GetLifetimeService</a></td><td>
Retrieves the current lifetime service object that controls the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/6szz9afc" target="_blank">GetService</a></td><td>
Returns an object that represents a service provided by the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> or by its <a href="http://msdn2.microsoft.com/en-us/library/bxa2xz9d" target="_blank">Container</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Vanara_Windows_Forms_TaskDialog_HookProc">HookProc</a></td><td>
Defines the common dialog box hook procedure that is overridden to add specific functionality to a common dialog box.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/db6d96tw" target="_blank">CommonDialog.HookProc(IntPtr, Int32, IntPtr, IntPtr)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zwt5tzck" target="_blank">InitializeLifetimeService</a></td><td>
Obtains a lifetime service object to control the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone()</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131262" target="_blank">MemberwiseClone(Boolean)</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/340d36tx" target="_blank">OnHelpRequest</a></td><td>
Raises the <a href="http://msdn2.microsoft.com/en-us/library/90c7cfk5" target="_blank">HelpRequest</a> event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/54yt69tx" target="_blank">CommonDialog</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/kb15d4bz" target="_blank">OwnerWndProc</a></td><td>
Defines the owner window procedure that is overridden to add specific functionality to a common dialog box.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/54yt69tx" target="_blank">CommonDialog</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Forms_TaskDialog_PerformButtonClick">PerformButtonClick</a></td><td>
Simulate the action of a button click in the TaskDialog. This can be a DialogResult value or the ButtonID set on a TasDialogButton set on TaskDialog.Buttons.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Forms_TaskDialog_PerformVerificationClick">PerformVerificationClick</a></td><td>
Check or uncheck the verification checkbox in the TaskDialog.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Forms_TaskDialog_Reset">Reset</a></td><td>
Resets the Task Dialog to the state when first constructed, all properties set to their default value.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2ysca6ae" target="_blank">CommonDialog.Reset()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Vanara_Windows_Forms_TaskDialog_RunDialog">RunDialog</a></td><td>
The required implementation of CommonDialog that shows the Task Dialog.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/w86174ak" target="_blank">CommonDialog.RunDialog(IntPtr)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Windows_Forms_TaskDialog_Show_1">Show(String, String, String[], TaskDialogIcon)</a></td><td>
Displays a task dialog with the specified main instruction, caption, custom buttons, and icon.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Windows_Forms_TaskDialog_Show">Show(String, String, String, TaskDialogCommonButtons, TaskDialogIcon)</a></td><td>
Displays a task dialog with the specified main instruction, content, caption, buttons, and icon.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Windows_Forms_TaskDialog_Show_4">Show(IWin32Window, String, String, String[], TaskDialogIcon)</a></td><td>
Displays a task dialog in front of the specified window and with the specified main instruction, caption, custom buttons, and icon.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Windows_Forms_TaskDialog_Show_3">Show(IWin32Window, String, String, String, TaskDialogCommonButtons, TaskDialogIcon)</a></td><td>
Displays a task dialog in front of the specified window and with the specified main instruction, content, caption, buttons, and icon.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Windows_Forms_TaskDialog_Show_2">Show(IWin32Window, String, String, String, String[], TaskDialogCommonButtons, TaskDialogIcon)</a></td><td>
Displays a task dialog in front of the specified window and with the specified main instruction, content, caption, buttons, and icon.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/e61ft40c" target="_blank">ShowDialog()</a></td><td>
Runs a common dialog box with a default owner.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/54yt69tx" target="_blank">CommonDialog</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/9a55b9ds" target="_blank">ShowDialog(IWin32Window)</a></td><td>
Runs a common dialog box with the specified owner.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/54yt69tx" target="_blank">CommonDialog</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/z819d1t5" target="_blank">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> containing the name of the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>, if any. This method should not be overridden.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr></table>&nbsp;
<a href="#taskdialog-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Vanara_Windows_Forms_TaskDialog_ButtonClicked">ButtonClicked</a></td><td>
Occurs when a button is clicked.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Vanara_Windows_Forms_TaskDialog_Closed">Closed</a></td><td>
Occurs when the dialog is closed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/adz0f023" target="_blank">Disposed</a></td><td>
Occurs when the component is disposed by a call to the <a href="http://msdn2.microsoft.com/en-us/library/3cc9y48w" target="_blank">Dispose()</a> method.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Vanara_Windows_Forms_TaskDialog_Expanded">Expanded</a></td><td>
Occurs when the expando button is clicked and the dialog expands or contracts.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/90c7cfk5" target="_blank">HelpRequest</a></td><td>
Occurs when the user clicks the Help button on a common dialog box.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/54yt69tx" target="_blank">CommonDialog</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Vanara_Windows_Forms_TaskDialog_LinkClicked">LinkClicked</a></td><td>
Occurs when a link is clicked.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Vanara_Windows_Forms_TaskDialog_Load">Load</a></td><td>
Occurs before the dialog is displayed for the first time.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Vanara_Windows_Forms_TaskDialog_RadioButtonClicked">RadioButtonClicked</a></td><td>
Occurs when a radio button is clicked.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Vanara_Windows_Forms_TaskDialog_Timer">Timer</a></td><td>
Occurs when the timer fires.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Vanara_Windows_Forms_TaskDialog_VerificationClicked">VerificationClicked</a></td><td>
Occurs when the verification check box is checked or unchecked.</td></tr></table>&nbsp;
<a href="#taskdialog-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Windows_Forms_DesktopWindowManager_EnableBlurBehind">EnableBlurBehind(Boolean)</a></td><td>Overloaded.  
Enable the Aero "Blur Behind" effect on the whole client area. Background must be black.
 (Defined by <a href="T_Vanara_Windows_Forms_DesktopWindowManager">DesktopWindowManager</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Windows_Forms_DesktopWindowManager_EnableBlurBehind_1">EnableBlurBehind(Graphics, Region, Boolean, Boolean)</a></td><td>Overloaded.  
Enable the Aero "Blur Behind" effect on a specific region of a drawing area. Background must be black.
 (Defined by <a href="T_Vanara_Windows_Forms_DesktopWindowManager">DesktopWindowManager</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Windows_Forms_DesktopWindowManager_ExtendFrameIntoClientArea">ExtendFrameIntoClientArea</a></td><td>
Extends the window frame beyond the client area.
 (Defined by <a href="T_Vanara_Windows_Forms_DesktopWindowManager">DesktopWindowManager</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_GetPropertyValue__1">GetPropertyValue(T)</a></td><td>
Gets a named property value from an object.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Windows_Forms_DesktopWindowManager_GetWindowAttribute__1">GetWindowAttribute(T)</a></td><td>
Gets the specified window attribute from the Desktop Window Manager (DWM).
 (Defined by <a href="T_Vanara_Windows_Forms_DesktopWindowManager">DesktopWindowManager</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_InvokeMethod">InvokeMethod(String, Object[])</a></td><td>Overloaded.  
Invokes a named method on an object with parameters and no return value.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_InvokeMethod_1">InvokeMethod(String, Type[], Object[])</a></td><td>Overloaded.  
Invokes a named method on an object with parameters and no return value.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_InvokeMethod__1">InvokeMethod(T)(String, Object[])</a></td><td>Overloaded.  
Invokes a named method on an object with parameters and no return value.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_InvokeMethod__1_1">InvokeMethod(T)(String, Type[], Object[])</a></td><td>Overloaded.  
Invokes a named method on an object with parameters and no return value.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_MapPointExtension_MapPoint">MapPoint</a></td><td> (Defined by <a href="T_Vanara_Extensions_MapPointExtension">MapPointExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_MapPointExtension_MapPoints">MapPoints</a></td><td> (Defined by <a href="T_Vanara_Extensions_MapPointExtension">MapPointExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_MapPointExtension_MapPointToClient">MapPointToClient</a></td><td> (Defined by <a href="T_Vanara_Extensions_MapPointExtension">MapPointExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_MapPointExtension_MapRectangle">MapRectangle</a></td><td> (Defined by <a href="T_Vanara_Extensions_MapPointExtension">MapPointExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Windows_Forms_DesktopWindowManager_SetWindowAttribute__1">SetWindowAttribute(T)</a></td><td>
Sets the specified window attribute through the Desktop Window Manager (DWM).
 (Defined by <a href="T_Vanara_Windows_Forms_DesktopWindowManager">DesktopWindowManager</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_VisualStylesRendererExtension_SetWindowTheme">SetWindowTheme</a></td><td>
Sets the window theme.
 (Defined by <a href="T_Vanara_Extensions_VisualStylesRendererExtension">VisualStylesRendererExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_VisualStylesRendererExtension_SetWindowThemeAttribute">SetWindowThemeAttribute</a></td><td>
Sets attributes to control how visual styles are applied to a specified window.
 (Defined by <a href="T_Vanara_Extensions_VisualStylesRendererExtension">VisualStylesRendererExtension</a>.)</td></tr></table>&nbsp;
<a href="#taskdialog-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />