# Vanara.InteropServices Namespace
 

Interop helper classes


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_InteropServices_CorrespondingTypeAttribute">CorrespondingTypeAttribute</a></td><td>
Attribute for enum values that provides information about corresponding types and related actions. Useful for Get/Set methods that use an enumeration value to determine the type to get or set.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_InteropServices_CoTaskMemoryMethods">CoTaskMemoryMethods</a></td><td>
Unmanaged memory methods for COM.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_InteropServices_CoTaskMemStringMarshaler">CoTaskMemStringMarshaler</a></td><td>
Marshals strings that are allocated by native code and must be freed using CoTaskMemFree after use.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_InteropServices_GenericSafeHandle">GenericSafeHandle</a></td><td>
A <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a> that takes a delegate in the constructor that closes the supplied handle.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_InteropServices_HGlobalMemoryMethods">HGlobalMemoryMethods</a></td><td>
Unmanaged memory methods for HGlobal.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_InteropServices_MarshalingStream">MarshalingStream</a></td><td>
A <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> derivative for working with unmanaged memory.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_InteropServices_PinnedObject">PinnedObject</a></td><td>
A safe class that represents an object that is pinned in memory.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_InteropServices_SafeByteArray">SafeByteArray</a></td><td>
An safe unmanaged array of bytes allocated on the global heap.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_InteropServices_SafeCoTaskMemHandle">SafeCoTaskMemHandle</a></td><td>
A <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a> for memory allocated via COM.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_InteropServices_SafeCoTaskMemString">SafeCoTaskMemString</a></td><td>
Safely handles an unmanaged memory allocated Unicode string.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_InteropServices_SafeHGlobalHandle">SafeHGlobalHandle</a></td><td>
A <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a> for memory allocated via LocalAlloc.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_InteropServices_SafeMemoryHandle_1">SafeMemoryHandle(TMem)</a></td><td>
Abstract base class for all SafeHandle derivatives that encapsulate handling unmanaged memory.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Vanara_InteropServices_SafeMemoryHandleExt_1">SafeMemoryHandleExt(TMem)</a></td><td>
A <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a> for memory allocated via COM.</td></tr></table>

## Structures
&nbsp;<table><tr><th></th><th>Structure</th><th>Description</th></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Vanara_InteropServices_StrPtrAnsi">StrPtrAnsi</a></td><td>
The StrPtr structure represents a LPWSTR.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Vanara_InteropServices_StrPtrAuto">StrPtrAuto</a></td><td>
The StrPtr structure represents a LPTSTR.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_Vanara_InteropServices_StrPtrUni">StrPtrUni</a></td><td>
The StrPtr structure represents a LPWSTR.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_Vanara_InteropServices_IMemoryMethods">IMemoryMethods</a></td><td>
Interface to capture unmanaged memory methods.</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_Vanara_InteropServices_ISafeMemoryHandle">ISafeMemoryHandle</a></td><td>
Interface for classes that support safe memory pointers.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Vanara_InteropServices_CorrepsondingAction">CorrepsondingAction</a></td><td>
Actions that can be taken with a corresponding type.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Vanara_InteropServices_StringListPackMethod">StringListPackMethod</a></td><td>
Method used to pack a list of strings into memory.</td></tr></table>&nbsp;
