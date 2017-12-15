# ShellFileInfo Class
 

Information and icons for any shell file.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/975xhcs9" target="_blank">System.IO.FileSystemInfo</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Vanara.Windows.Shell.ShellFileInfo<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Vanara_Windows_Shell_ShellLink">Vanara.Windows.Shell.ShellLink</a><br />
**Namespace:**&nbsp;<a href="N_Vanara_Windows_Shell">Vanara.Windows.Shell</a><br />**Assembly:**&nbsp;Vanara.Windows.Shell (in Vanara.Windows.Shell.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public class ShellFileInfo : FileSystemInfo
```

**VB**<br />
``` VB
Public Class ShellFileInfo
	Inherits FileSystemInfo
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Windows.Shell/ShellFileInfo.cs" title="View the source code">View Source</a><br />
The ShellFileInfo type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Vanara_Windows_Shell_ShellFileInfo__ctor">ShellFileInfo()</a></td><td>
Initializes a new instance of the ShellFileInfo class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellFileInfo__ctor_1">ShellFileInfo(String)</a></td><td>
Initializes a new instance of the ShellFileInfo class, which acts as a wrapper for a file path within the Windows Shell.</td></tr></table>&nbsp;
<a href="#shellfileinfo-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4hbkc9z9" target="_blank">Attributes</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/975xhcs9" target="_blank">FileSystemInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wf7120ha" target="_blank">CreationTime</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/975xhcs9" target="_blank">FileSystemInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/73k4xz4k" target="_blank">CreationTimeUtc</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/975xhcs9" target="_blank">FileSystemInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellFileInfo_DisplayName">DisplayName</a></td><td>
Gets the display name for the file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellFileInfo_ExecutableType">ExecutableType</a></td><td>
Gets the executable type of the file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellFileInfo_Exists">Exists</a></td><td>
Gets a value indicating whether the file or directory exists.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bbbz3cfe" target="_blank">FileSystemInfo.Exists</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zcc3dsef" target="_blank">Extension</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/975xhcs9" target="_blank">FileSystemInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/yy2hs5da" target="_blank">FullName</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/975xhcs9" target="_blank">FileSystemInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellFileInfo_IconFilePath">IconFilePath</a></td><td>
Gets the name of the file that contains the icon representing this shell item.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellFileInfo_IconOverlayIndex">IconOverlayIndex</a></td><td>
Gets the index of the icon overlay.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellFileInfo_LargeIcon">LargeIcon</a></td><td>
Gets the large icon for the file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/556z1d47" target="_blank">LastAccessTime</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/975xhcs9" target="_blank">FileSystemInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/tsazt3h4" target="_blank">LastAccessTimeUtc</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/975xhcs9" target="_blank">FileSystemInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ss17a3ae" target="_blank">LastWriteTime</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/975xhcs9" target="_blank">FileSystemInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/454zbts9" target="_blank">LastWriteTimeUtc</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/975xhcs9" target="_blank">FileSystemInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellFileInfo_Length">Length</a></td><td>
Gets the size, in bytes, of the current link file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellFileInfo_Name">Name</a></td><td>
For files, gets the name of the file. For directories, gets the name of the last directory in the hierarchy if a hierarchy exists. Otherwise, the Name property gets the name of the directory.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bbxw83zf" target="_blank">FileSystemInfo.Name</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellFileInfo_ShellAttributes">ShellAttributes</a></td><td>
Gets the size the file requires on disk taking into account NTFS compression.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellFileInfo_SmallIcon">SmallIcon</a></td><td>
Gets the small icon for the file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellFileInfo_SystemIcon">SystemIcon</a></td><td>
Gets the icon for this shell item from the system.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellFileInfo_TypeName">TypeName</a></td><td>
Gets the type name for the file.</td></tr></table>&nbsp;
<a href="#shellfileinfo-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2ch65xad" target="_blank">CreateObjRef</a></td><td>
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellFileInfo_Delete">Delete</a></td><td>
Permanently deletes the file.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4a567zbb" target="_blank">FileSystemInfo.Delete()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Windows_Shell_ShellFileInfo_GetClonedIcon">GetClonedIcon</a></td><td>
Gets an <a href="http://msdn2.microsoft.com/en-us/library/wkat843k" target="_blank">Icon</a> from an icon handle.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellFileInfo_GetIcon">GetIcon</a></td><td>
Gets the icon defined by the set of flags provided.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c6y7316f" target="_blank">GetLifetimeService</a></td><td>
Retrieves the current lifetime service object that controls the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/y113s09t" target="_blank">GetObjectData</a></td><td>
Sets the <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> object with the file name and additional exception information.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/975xhcs9" target="_blank">FileSystemInfo</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zwt5tzck" target="_blank">InitializeLifetimeService</a></td><td>
Obtains a lifetime service object to control the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone()</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131262" target="_blank">MemberwiseClone(Boolean)</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2edhwdhk" target="_blank">Refresh</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/975xhcs9" target="_blank">FileSystemInfo</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Vanara_Windows_Shell_ShellFileInfo_SetName">SetName</a></td><td>
Sets the name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellFileInfo_ToString">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#shellfileinfo-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zk516z3c" target="_blank">FullPath</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/975xhcs9" target="_blank">FileSystemInfo</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="http://msdn2.microsoft.com/en-us/library/d1hf6cea" target="_blank">OriginalPath</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/975xhcs9" target="_blank">FileSystemInfo</a>.)</td></tr></table>&nbsp;
<a href="#shellfileinfo-class">Back to Top</a>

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
<a href="#shellfileinfo-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Vanara_Windows_Shell">Vanara.Windows.Shell Namespace</a><br />