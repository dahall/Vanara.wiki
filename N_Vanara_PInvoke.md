# Vanara.PInvoke Namespace
 

Structures and classes to support PInvoke actions.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_PInvoke_Lib">Lib</a></td><td>
Holds string values for all used external API libraries.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_PInvoke_Macros">Macros</a></td><td>
Platform invokable enumerated types, constants and functions from windows.h</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_PInvoke_OBJECT_TYPE_LIST">OBJECT_TYPE_LIST</a></td><td>
Identifies an object type element in a hierarchy of object types. An array of OBJECT_TYPE_LIST structures to define a hierarchy of an object and its subobjects, such as property sets and properties.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_PInvoke_OverlappedAsync">OverlappedAsync</a></td><td>
Helper methods to work with asynchronous methods using <a href="http://msdn2.microsoft.com/en-us/library/7hyt05sc" target="_blank">NativeOverlapped</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_PInvoke_OverlappedAsync_OverlappedAsyncResult">OverlappedAsync.OverlappedAsyncResult</a></td><td>
Holds all pertinent information for handling results and errors in an overlapped set of method calls.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_PInvoke_PInvokeDataAttribute">PInvokeDataAttribute</a></td><td>
Captures information about P/Invoke calls.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_PInvoke_PRECT">PRECT</a></td><td>
Defines the coordinates of the upper-left and lower-right corners of a rectangle.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_PInvoke_SafeResourceId">SafeResourceId</a></td><td>
Represents a system resource name that can identify as a string, integer, or pointer.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_PInvoke_SECURITY_ATTRIBUTES">SECURITY_ATTRIBUTES</a></td><td>
The SECURITY_ATTRIBUTES structure contains the security descriptor for an object and specifies whether the handle retrieved by specifying this structure is inheritable. This structure provides security settings for objects created by various functions, such as CreateFile, CreatePipe, CreateProcess, RegCreateKeyEx, or RegSaveKeyEx.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_PInvoke_WIN32_FIND_DATA">WIN32_FIND_DATA</a></td><td>
Contains information about the file that is found by the FindFirstFile, FindFirstFileEx, or FindNextFile function.</td></tr></table>

## Structures
&nbsp;<table><tr><th></th><th>Structure</th><th>Description</th></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Vanara_PInvoke_HRESULT">HRESULT</a></td><td>
Formal replacement for the Windows HRESULT definition. In windows.h, it is a defined UINT value. For .NET, this class strongly types the value. 
The 32-bit value is organized as follows:
&nbsp;<table><tr><td>Bit</td><td>31</td><td>30</td><td>29</td><td>28</td><td>27</td><td>26 - 16</td><td>15 - 0</td></tr><tr><td>Field</td><td>Severity</td><td>Severity</td><td>Customer</td><td>NT status</td><td>MsgID</td><td>Facility</td><td>Code</td></tr></table></td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Vanara_PInvoke_NTStatus">NTStatus</a></td><td>
Formal replacement for the Windows NTStatus definition. In ntstatus.h, it is a defined UINT value. For .NET, this class strongly types the value. 
The 32-bit value is organized as follows:
&nbsp;<table><tr><td>Bit</td><td>0 - 1</td><td>2</td><td>3</td><td>4 - 15</td><td>16 - 31</td></tr><tr><td>Field</td><td>Sev</td><td>Customer</td><td>Reserved</td><td>Facility</td><td>Code</td></tr></table></td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Vanara_PInvoke_RECT">RECT</a></td><td>
Defines the coordinates of the upper-left and lower-right corners of a rectangle.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Vanara_PInvoke_ResourceId">ResourceId</a></td><td>
Helper structure to use for a pointer that can morph into a string, pointer or integer.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Vanara_PInvoke_ResourceIdUni">ResourceIdUni</a></td><td>
Helper structure to use for a pointer that can morph into a string, pointer or integer.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Vanara_PInvoke_SIZE">SIZE</a></td><td>
The SIZE structure specifies the width and height of a rectangle.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Vanara_PInvoke_SYSTEMTIME">SYSTEMTIME</a></td><td>
Specifies a date and time, using individual members for the month, day, year, weekday, hour, minute, second, and millisecond. The time is either in coordinated universal time (UTC) or local time, depending on the function that is being called.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Vanara_PInvoke_Win32Error">Win32Error</a></td><td>
Represents a Win32 Error Code. This can be used in place of a return value.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Vanara_PInvoke_ACCESS_MASK">ACCESS_MASK</a></td><td>
Access flags.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Vanara_PInvoke_DrawTextFlags">DrawTextFlags</a></td><td>
The formatting options for DrawText.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Vanara_PInvoke_FileFlagsAndAttributes">FileFlagsAndAttributes</a></td><td>
File attributes are metadata values stored by the file system on disk and are used by the system and are available to developers via various file I/O APIs.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Vanara_PInvoke_HRESULT_FacilityCode">HRESULT.FacilityCode</a></td><td>
Enumeration of facility codes</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Vanara_PInvoke_HRESULT_SeverityLevel">HRESULT.SeverityLevel</a></td><td>
A value indicating whether an <a href="T_Vanara_PInvoke_HRESULT">HRESULT</a> is a success (Severity bit 31 equals 0).</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Vanara_PInvoke_NTStatus_FacilityCode">NTStatus.FacilityCode</a></td><td>
Enumeration of facility codes</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Vanara_PInvoke_NTStatus_SeverityLevel">NTStatus.SeverityLevel</a></td><td>
A value indicating the severity of an <a href="T_Vanara_PInvoke_NTStatus">NTStatus</a> value (bits 30-31).</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Vanara_PInvoke_ObjectTypeListLevel">ObjectTypeListLevel</a></td><td>
Valid values for the <a href="F_Vanara_PInvoke_OBJECT_TYPE_LIST_level">level</a> field.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Vanara_PInvoke_PInvokeClient">PInvokeClient</a></td><td>
Flags that determine the minimum supported client(s) for a P/Invoke function.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Vanara_PInvoke_ProcessorArchitecture">ProcessorArchitecture</a></td><td>
Processor architecture</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Vanara_PInvoke_ResourceType">ResourceType</a></td><td>
Predefined resource types.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Vanara_PInvoke_SECURITY_INFORMATION">SECURITY_INFORMATION</a></td><td>
The SECURITY_INFORMATION data type identifies the object-related security information being set or queried. This security information includes:
&nbsp;<ul><li><strong>The owner of an object</strong> -</li><li><strong>The primary group of an object</strong> -</li><li><strong>The discretionary access control list (DACL) of an object</strong> -</li><li><strong>The system access control list (SACL) of an object</strong> -</li></ul></td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Vanara_PInvoke_ShowWindowCommand">ShowWindowCommand</a></td><td>
The flags that specify how an application is to be displayed when it is opened.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Vanara_PInvoke_STGM">STGM</a></td><td>
The STGM constants are flags that indicate conditions for creating and deleting the object and access modes for the object. The STGM constants are included in the IStorage, IStream, and IPropertySetStorage interfaces and in the StgCreateDocfile, StgCreateStorageEx, StgCreateDocfileOnILockBytes, StgOpenStorage, and StgOpenStorageEx functions. 
These elements are often combined using an OR operator. They are interpreted in groups as listed in the following table. It is not valid to use more than one element from a single group.

Use a flag from the creation group when creating an object, such as with StgCreateStorageEx or IStorage::CreateStream.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Vanara_PInvoke_SystemShutDownReason">SystemShutDownReason</a></td><td>
Flags used in the ExitWindowsEx, InitiateShutdown and InitiateSystemShutdownEx functions.</td></tr></table>&nbsp;
