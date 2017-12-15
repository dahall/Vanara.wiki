# WIN32_FIND_DATA Class
 

Contains information about the file that is found by the FindFirstFile, FindFirstFileEx, or FindNextFile function.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Vanara.PInvoke.WIN32_FIND_DATA<br />
**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public class WIN32_FIND_DATA
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Class WIN32_FIND_DATA
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinBase/WIN32_FIND_DATA.cs" title="View the source code">View Source</a><br />
The WIN32_FIND_DATA type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_WIN32_FIND_DATA__ctor">WIN32_FIND_DATA</a></td><td>
Initializes a new instance of the WIN32_FIND_DATA class</td></tr></table>&nbsp;
<a href="#win32_find_data-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_PInvoke_WIN32_FIND_DATA_FileSize">FileSize</a></td><td>
Gets the size of the file, combining <a href="F_Vanara_PInvoke_WIN32_FIND_DATA_nFileSizeLow">nFileSizeLow</a> and <a href="F_Vanara_PInvoke_WIN32_FIND_DATA_nFileSizeHigh">nFileSizeHigh</a>.</td></tr></table>&nbsp;
<a href="#win32_find_data-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#win32_find_data-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_WIN32_FIND_DATA_cAlternateFileName">cAlternateFileName</a></td><td>
An alternative name for the file. 
This name is in the classic 8.3 file name format.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_WIN32_FIND_DATA_cFileName">cFileName</a></td><td>
The name of the file.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_WIN32_FIND_DATA_dwFileAttributes">dwFileAttributes</a></td><td>
The file attributes of a file. 
For possible values and their descriptions, see <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/gg258117(v=vs.85).aspx">File Attribute Constants</a>.

The FILE_ATTRIBUTE_SPARSE_FILE attribute on the file is set if any of the streams of the file have ever been sparse.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_WIN32_FIND_DATA_dwReserved0">dwReserved0</a></td><td>
If the dwFileAttributes member includes the FILE_ATTRIBUTE_REPARSE_POINT attribute, this member specifies the reparse point tag. 
Otherwise, this value is undefined and should not be used.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_WIN32_FIND_DATA_dwReserved1">dwReserved1</a></td><td>
Reserved for future use.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_WIN32_FIND_DATA_ftCreationTime">ftCreationTime</a></td><td>
A FILETIME structure that specifies when a file or directory was created. 
If the underlying file system does not support creation time, this member is zero.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_WIN32_FIND_DATA_ftLastAccessTime">ftLastAccessTime</a></td><td>
A FILETIME structure. 
For a file, the structure specifies when the file was last read from, written to, or for executable files, run.

For a directory, the structure specifies when the directory is created. If the underlying file system does not support last access time, this member is zero.

On the FAT file system, the specified date for both files and directories is correct, but the time of day is always set to midnight.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_WIN32_FIND_DATA_ftLastWriteTime">ftLastWriteTime</a></td><td>
A FILETIME structure. 
For a file, the structure specifies when the file was last written to, truncated, or overwritten, for example, when WriteFile or SetEndOfFile are used. The date and time are not updated when file attributes or security descriptors are changed.

For a directory, the structure specifies when the directory is created. If the underlying file system does not support last write time, this member is zero.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_WIN32_FIND_DATA_nFileSizeHigh">nFileSizeHigh</a></td><td>
The high-order DWORD value of the file size, in bytes. 
This value is zero unless the file size is greater than MAXDWORD.

The size of the file is equal to (nFileSizeHigh * (MAXDWORD+1)) + nFileSizeLow.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_WIN32_FIND_DATA_nFileSizeLow">nFileSizeLow</a></td><td>
The low-order DWORD value of the file size, in bytes.</td></tr></table>&nbsp;
<a href="#win32_find_data-class">Back to Top</a>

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
<a href="#win32_find_data-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />