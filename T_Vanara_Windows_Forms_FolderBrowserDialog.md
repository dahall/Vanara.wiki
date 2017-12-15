# FolderBrowserDialog Class
 

Class to let the user browse for a folder.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">System.ComponentModel.Component</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/54yt69tx" target="_blank">System.Windows.Forms.CommonDialog</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Vanara.Windows.Forms.FolderBrowserDialog<br />
**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public class FolderBrowserDialog : CommonDialog
```

**VB**<br />
``` VB
Public Class FolderBrowserDialog
	Inherits CommonDialog
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Dialogs/FolderBrowserDialog.cs" title="View the source code">View Source</a><br />
The FolderBrowserDialog type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Forms_FolderBrowserDialog__ctor">FolderBrowserDialog</a></td><td>
Initializes a new instance of the FolderBrowserDialog class.</td></tr></table>&nbsp;
<a href="#folderbrowserdialog-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_FolderBrowserDialog_BrowseOption">BrowseOption</a></td><td>
Gets or sets the types of items to browse.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/w2kf6w79" target="_blank">CanRaiseEvents</a></td><td>
Gets a value indicating whether the component can raise an event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_FolderBrowserDialog_Caption">Caption</a></td><td>
Gets or sets the caption of the dialog box.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3c1xtx35" target="_blank">Container</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/z7xdfy67" target="_blank">IContainer</a> that contains the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_FolderBrowserDialog_Description">Description</a></td><td>
Gets or sets the description shown to the user.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c58hb4bw" target="_blank">DesignMode</a></td><td>
Gets a value that indicates whether the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> is currently in design mode.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/xe4ht2sc" target="_blank">Events</a></td><td>
Gets the list of event handlers that are attached to this <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_FolderBrowserDialog_Expanded">Expanded</a></td><td>
Gets or sets whether to automatically expand the tree when shown.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_FolderBrowserDialog_HideDomainFolders">HideDomainFolders</a></td><td>
Gets or sets whether to hide network folders below the domain level in the tree.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_FolderBrowserDialog_LocalFileSystemOnly">LocalFileSystemOnly</a></td><td>
Gets or sets whether to return only file system folders.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_FolderBrowserDialog_OkText">OkText</a></td><td>
Gets or sets the text on the OK button.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_FolderBrowserDialog_RootFolder">RootFolder</a></td><td>
Gets or sets the root folder.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_FolderBrowserDialog_RootFolderPIDL">RootFolderPIDL</a></td><td>
Gets or sets the PIDL associated with the root folder. This can be used to specify a non-known folder as the root.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_FolderBrowserDialog_SelectedItem">SelectedItem</a></td><td>
Gets or sets the item selected by the user. The initially selected item if set before the dialog box is shown.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_FolderBrowserDialog_SelectedItemImage">SelectedItemImage</a></td><td>
Gets the image from the system image list associated with the selected item.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_FolderBrowserDialog_SelectedItemPIDL">SelectedItemPIDL</a></td><td>
Gets the PIDL associated with the selected item.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_FolderBrowserDialog_ShowFileJunctions">ShowFileJunctions</a></td><td>
Gets or sets whether or not to show file junctions, such as a library or compressed file. This only is available in Windows 7 and later.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_FolderBrowserDialog_ShowFolderPathEditBox">ShowFolderPathEditBox</a></td><td>
Gets or sets whether or not to show an edit box for the folder path.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_FolderBrowserDialog_ShowNewFolderButton">ShowNewFolderButton</a></td><td>
Gets or sets whether or not to show the new folder button.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/1fycyexx" target="_blank">Site</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/bafktt51" target="_blank">ISite</a> of the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/49es466b" target="_blank">Tag</a></td><td>
Gets or sets an object that contains data about the control.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/54yt69tx" target="_blank">CommonDialog</a>.)</td></tr></table>&nbsp;
<a href="#folderbrowserdialog-class">Back to Top</a>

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
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/db6d96tw" target="_blank">HookProc</a></td><td>
Defines the common dialog box hook procedure that is overridden to add specific functionality to a common dialog box.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/54yt69tx" target="_blank">CommonDialog</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zwt5tzck" target="_blank">InitializeLifetimeService</a></td><td>
Obtains a lifetime service object to control the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone()</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131262" target="_blank">MemberwiseClone(Boolean)</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/340d36tx" target="_blank">OnHelpRequest</a></td><td>
Raises the <a href="http://msdn2.microsoft.com/en-us/library/90c7cfk5" target="_blank">HelpRequest</a> event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/54yt69tx" target="_blank">CommonDialog</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/kb15d4bz" target="_blank">OwnerWndProc</a></td><td>
Defines the owner window procedure that is overridden to add specific functionality to a common dialog box.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/54yt69tx" target="_blank">CommonDialog</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Forms_FolderBrowserDialog_Reset">Reset</a></td><td>
When overridden in a derived class, resets the properties of a common dialog box to their default values.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2ysca6ae" target="_blank">CommonDialog.Reset()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Vanara_Windows_Forms_FolderBrowserDialog_RunDialog">RunDialog</a></td><td>
Shows the dialog box to let the user browse for and select a folder.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/w86174ak" target="_blank">CommonDialog.RunDialog(IntPtr)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/e61ft40c" target="_blank">ShowDialog()</a></td><td>
Runs a common dialog box with a default owner.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/54yt69tx" target="_blank">CommonDialog</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/9a55b9ds" target="_blank">ShowDialog(IWin32Window)</a></td><td>
Runs a common dialog box with the specified owner.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/54yt69tx" target="_blank">CommonDialog</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/z819d1t5" target="_blank">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> containing the name of the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>, if any. This method should not be overridden.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr></table>&nbsp;
<a href="#folderbrowserdialog-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/adz0f023" target="_blank">Disposed</a></td><td>
Occurs when the component is disposed by a call to the <a href="http://msdn2.microsoft.com/en-us/library/3cc9y48w" target="_blank">Dispose()</a> method.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/90c7cfk5" target="_blank">HelpRequest</a></td><td>
Occurs when the user clicks the Help button on a common dialog box.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/54yt69tx" target="_blank">CommonDialog</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Vanara_Windows_Forms_FolderBrowserDialog_Initialized">Initialized</a></td><td>
Occurs when dialog box has been initialized and primary values have been set.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Vanara_Windows_Forms_FolderBrowserDialog_InvalidFolderSelected">InvalidFolderSelected</a></td><td>
Event that is raised when the user selects an invalid folder.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Vanara_Windows_Forms_FolderBrowserDialog_SelectedItemChanged">SelectedItemChanged</a></td><td>
Occurs when <a href="P_Vanara_Windows_Forms_FolderBrowserDialog_SelectedItem">SelectedItem</a> property has changed.</td></tr></table>&nbsp;
<a href="#folderbrowserdialog-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_GetPropertyValue__1">GetPropertyValue(T)</a></td><td>
Gets a named property value from an object.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_InvokeMethod">InvokeMethod(String, Object[])</a></td><td>Overloaded.  
Invokes a named method on an object with parameters and no return value.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_InvokeMethod_1">InvokeMethod(String, Type[], Object[])</a></td><td>Overloaded.  
Invokes a named method on an object with parameters and no return value.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_InvokeMethod__1">InvokeMethod(T)(String, Object[])</a></td><td>Overloaded.  
Invokes a named method on an object with parameters and no return value.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_InvokeMethod__1_1">InvokeMethod(T)(String, Type[], Object[])</a></td><td>Overloaded.  
Invokes a named method on an object with parameters and no return value.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr></table>&nbsp;
<a href="#folderbrowserdialog-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Vanara_Windows_Forms">Vanara.Windows.Forms Namespace</a><br />