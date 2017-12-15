# ShellLink Class
 

Represents a Shell Shortcut (.lnk) file.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/975xhcs9" target="_blank">System.IO.FileSystemInfo</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Vanara_Windows_Shell_ShellFileInfo">Vanara.Windows.Shell.ShellFileInfo</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Vanara.Windows.Shell.ShellLink<br />
**Namespace:**&nbsp;<a href="N_Vanara_Windows_Shell">Vanara.Windows.Shell</a><br />**Assembly:**&nbsp;Vanara.Windows.Shell (in Vanara.Windows.Shell.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public sealed class ShellLink : ShellFileInfo, 
	IDisposable
```

**VB**<br />
``` VB
Public NotInheritable Class ShellLink
	Inherits ShellFileInfo
	Implements IDisposable
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Windows.Shell/ShellLink.cs" title="View the source code">View Source</a><br />
The ShellLink type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellLink__ctor">ShellLink</a></td><td>
Initializes a new instance of the ShellLink class, which acts as a wrapper for a .lnk file.</td></tr></table>&nbsp;
<a href="#shelllink-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellLink_Arguments">Arguments</a></td><td>
Gets/sets any command line arguments associated with the link</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4hbkc9z9" target="_blank">Attributes</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/975xhcs9" target="_blank">FileSystemInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wf7120ha" target="_blank">CreationTime</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/975xhcs9" target="_blank">FileSystemInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/73k4xz4k" target="_blank">CreationTimeUtc</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/975xhcs9" target="_blank">FileSystemInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellLink_Description">Description</a></td><td>
Gets/sets the description of the link</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellFileInfo_DisplayName">DisplayName</a></td><td>
Gets the display name for the file.
 (Inherited from <a href="T_Vanara_Windows_Shell_ShellFileInfo">ShellFileInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellFileInfo_ExecutableType">ExecutableType</a></td><td>
Gets the executable type of the file.
 (Inherited from <a href="T_Vanara_Windows_Shell_ShellFileInfo">ShellFileInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellFileInfo_Exists">Exists</a></td><td>
Gets a value indicating whether the file or directory exists.
 (Inherited from <a href="T_Vanara_Windows_Shell_ShellFileInfo">ShellFileInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zcc3dsef" target="_blank">Extension</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/975xhcs9" target="_blank">FileSystemInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/yy2hs5da" target="_blank">FullName</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/975xhcs9" target="_blank">FileSystemInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellLink_HotKey">HotKey</a></td><td>
Gets/sets the HotKey to start the shortcut (if any).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellFileInfo_IconFilePath">IconFilePath</a></td><td>
Gets the name of the file that contains the icon representing this shell item.
 (Inherited from <a href="T_Vanara_Windows_Shell_ShellFileInfo">ShellFileInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellLink_IconIndex">IconIndex</a></td><td>
Gets the index of this icon within the icon path's resources.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellFileInfo_IconOverlayIndex">IconOverlayIndex</a></td><td>
Gets the index of the icon overlay.
 (Inherited from <a href="T_Vanara_Windows_Shell_ShellFileInfo">ShellFileInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellLink_IconPath">IconPath</a></td><td>
Gets the path to the file containing the icon for this shortcut.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellLink_IDList">IDList</a></td><td>
Get or sets the list of item identifiers for a Shell link.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellLink_IsReadOnly">IsReadOnly</a></td><td>
Gets or sets a value that determines if the current link file is read only.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellFileInfo_LargeIcon">LargeIcon</a></td><td>
Gets the large icon for the file.
 (Inherited from <a href="T_Vanara_Windows_Shell_ShellFileInfo">ShellFileInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/556z1d47" target="_blank">LastAccessTime</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/975xhcs9" target="_blank">FileSystemInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/tsazt3h4" target="_blank">LastAccessTimeUtc</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/975xhcs9" target="_blank">FileSystemInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ss17a3ae" target="_blank">LastWriteTime</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/975xhcs9" target="_blank">FileSystemInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/454zbts9" target="_blank">LastWriteTimeUtc</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/975xhcs9" target="_blank">FileSystemInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellFileInfo_Length">Length</a></td><td>
Gets the size, in bytes, of the current link file.
 (Inherited from <a href="T_Vanara_Windows_Shell_ShellFileInfo">ShellFileInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellFileInfo_Name">Name</a></td><td>
For files, gets the name of the file. For directories, gets the name of the last directory in the hierarchy if a hierarchy exists. Otherwise, the Name property gets the name of the directory.
 (Inherited from <a href="T_Vanara_Windows_Shell_ShellFileInfo">ShellFileInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellLink_Properties">Properties</a></td><td>
Gets a <a href="T_Vanara_Windows_Shell_PropertyStore">PropertyStore</a> object that provides access to shell properties of the file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellLink_RelativeTargetPath">RelativeTargetPath</a></td><td>
Gets/sets the relative path to the link's target</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellLink_RunAsAdministrator">RunAsAdministrator</a></td><td>
Gets or sets a value indicating whether the target is run with Administrator rights.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellFileInfo_ShellAttributes">ShellAttributes</a></td><td>
Gets the size the file requires on disk taking into account NTFS compression.
 (Inherited from <a href="T_Vanara_Windows_Shell_ShellFileInfo">ShellFileInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellLink_ShortTargetPath">ShortTargetPath</a></td><td>
Gets/sets the short (8.3 format) path to the link's target</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellLink_ShowState">ShowState</a></td><td>
Gets or sets the show command for a Shell link object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellFileInfo_SmallIcon">SmallIcon</a></td><td>
Gets the small icon for the file.
 (Inherited from <a href="T_Vanara_Windows_Shell_ShellFileInfo">ShellFileInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellFileInfo_SystemIcon">SystemIcon</a></td><td>
Gets the icon for this shell item from the system.
 (Inherited from <a href="T_Vanara_Windows_Shell_ShellFileInfo">ShellFileInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellLink_TargetPath">TargetPath</a></td><td>
Gets/sets the fully qualified path to the link's target</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellFileInfo_TypeName">TypeName</a></td><td>
Gets the type name for the file.
 (Inherited from <a href="T_Vanara_Windows_Shell_ShellFileInfo">ShellFileInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellLink_WorkingDirectory">WorkingDirectory</a></td><td>
Gets/sets the Working Directory for the Link</td></tr></table>&nbsp;
<a href="#shelllink-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellLink_CopyTo">CopyTo</a></td><td>
Copies an existing file to a new file, allowing the overwriting of an existing file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Windows_Shell_ShellLink_Create">Create</a></td><td>
Creates or overwrites a new link file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2ch65xad" target="_blank">CreateObjRef</a></td><td>
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellLink_Delete">Delete</a></td><td>
Permanently deletes the link file.
 (Overrides <a href="M_Vanara_Windows_Shell_ShellFileInfo_Delete">ShellFileInfo.Delete()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellLink_Dispose">Dispose</a></td><td>
Dispose the object, releasing the COM ShellLink object</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellLink_Equals">Equals</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, is equal to this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Vanara_Windows_Shell_ShellLink_Finalize">Finalize</a></td><td>
Call dispose just in case it hasn't happened yet
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellLink_GetAccessControl">GetAccessControl</a></td><td>
Gets a FileSecurity object that encapsulates the specified type of access control list (ACL) entries for the file described by the current FileInfo object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellLink_GetHashCode">GetHashCode</a></td><td>
Returns a hash code for this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellFileInfo_GetIcon">GetIcon</a></td><td>
Gets the icon defined by the set of flags provided.
 (Inherited from <a href="T_Vanara_Windows_Shell_ShellFileInfo">ShellFileInfo</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c6y7316f" target="_blank">GetLifetimeService</a></td><td>
Retrieves the current lifetime service object that controls the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/y113s09t" target="_blank">GetObjectData</a></td><td>
Sets the <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> object with the file name and additional exception information.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/975xhcs9" target="_blank">FileSystemInfo</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellLink_GetProperty__1">GetProperty(T)</a></td><td>
Gets the property specified by *key*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zwt5tzck" target="_blank">InitializeLifetimeService</a></td><td>
Obtains a lifetime service object to control the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellLink_MoveTo">MoveTo</a></td><td>
Moves a specified file to a new location, providing the option to specify a new file name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2edhwdhk" target="_blank">Refresh</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/975xhcs9" target="_blank">FileSystemInfo</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellLink_SetAccessControl">SetAccessControl</a></td><td>
Applies access control list (ACL) entries described by a FileSecurity object to the file described by the current FileInfo object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellLink_ToString">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents this instance.
 (Overrides <a href="M_Vanara_Windows_Shell_ShellFileInfo_ToString">ShellFileInfo.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#shelllink-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_FileInfoExtension_GetFileHandle">GetFileHandle</a></td><td> (Defined by <a href="T_Vanara_Extensions_FileInfoExtension">FileInfoExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_FileInfoExtension_GetNtfsCompression">GetNtfsCompression</a></td><td> (Defined by <a href="T_Vanara_Extensions_FileInfoExtension">FileInfoExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_FileInfoExtension_GetNtfsCompressionAsync">GetNtfsCompressionAsync</a></td><td> (Defined by <a href="T_Vanara_Extensions_FileInfoExtension">FileInfoExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_GetPropertyValue__1">GetPropertyValue(T)</a></td><td>
Gets a named property value from an object.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_InvokeMethod">InvokeMethod(String, Object[])</a></td><td>Overloaded.  
Invokes a named method on an object with parameters and no return value.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_InvokeMethod_1">InvokeMethod(String, Type[], Object[])</a></td><td>Overloaded.  
Invokes a named method on an object with parameters and no return value.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_InvokeMethod__1">InvokeMethod(T)(String, Object[])</a></td><td>Overloaded.  
Invokes a named method on an object with parameters and no return value.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_InvokeMethod__1_1">InvokeMethod(T)(String, Type[], Object[])</a></td><td>Overloaded.  
Invokes a named method on an object with parameters and no return value.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_FileInfoExtension_SetNtfsCompression">SetNtfsCompression</a></td><td> (Defined by <a href="T_Vanara_Extensions_FileInfoExtension">FileInfoExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_FileInfoExtension_SetNtfsCompressionAsync">SetNtfsCompressionAsync</a></td><td> (Defined by <a href="T_Vanara_Extensions_FileInfoExtension">FileInfoExtension</a>.)</td></tr></table>&nbsp;
<a href="#shelllink-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Vanara_Windows_Shell">Vanara.Windows.Shell Namespace</a><br />