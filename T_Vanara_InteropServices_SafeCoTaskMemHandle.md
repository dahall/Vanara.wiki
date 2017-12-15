# SafeCoTaskMemHandle Class
 

A <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a> for memory allocated via COM.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/9tcc8a46" target="_blank">System.Runtime.ConstrainedExecution.CriticalFinalizerObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">System.Runtime.InteropServices.SafeHandle</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Vanara_InteropServices_SafeMemoryHandle_1">Vanara.InteropServices.SafeMemoryHandle</a>(<a href="T_Vanara_InteropServices_CoTaskMemoryMethods">CoTaskMemoryMethods</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Vanara_InteropServices_SafeMemoryHandleExt_1">Vanara.InteropServices.SafeMemoryHandleExt</a>(<a href="T_Vanara_InteropServices_CoTaskMemoryMethods">CoTaskMemoryMethods</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Vanara.InteropServices.SafeCoTaskMemHandle<br />
**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public class SafeCoTaskMemHandle : SafeMemoryHandleExt<CoTaskMemoryMethods>
```

**VB**<br />
``` VB
Public Class SafeCoTaskMemHandle
	Inherits SafeMemoryHandleExt(Of CoTaskMemoryMethods)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/SafeCoTaskMemHandle.cs" title="View the source code">View Source</a><br />
The SafeCoTaskMemHandle type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_SafeCoTaskMemHandle__ctor">SafeCoTaskMemHandle(Byte[])</a></td><td>
Allocates from unmanaged memory to represent an array of pointers and marshals the unmanaged pointers (IntPtr) to the native array equivalent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_SafeCoTaskMemHandle__ctor_1">SafeCoTaskMemHandle(Int32)</a></td><td>
Initializes a new instance of the SafeCoTaskMemHandle class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_SafeCoTaskMemHandle__ctor_3">SafeCoTaskMemHandle(IntPtr[])</a></td><td>
Allocates from unmanaged memory to represent an array of pointers and marshals the unmanaged pointers (IntPtr) to the native array equivalent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_SafeCoTaskMemHandle__ctor_4">SafeCoTaskMemHandle(String)</a></td><td>
Allocates from unmanaged memory to represent a Unicode string (WSTR) and marshal this to a native PWSTR.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_SafeCoTaskMemHandle__ctor_2">SafeCoTaskMemHandle(IntPtr, Int32, Boolean)</a></td><td>
Initializes a new instance of the SafeCoTaskMemHandle class.</td></tr></table>&nbsp;
<a href="#safecotaskmemhandle-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/k25x6640" target="_blank">IsClosed</a></td><td>
Gets a value indicating whether the handle is closed.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_InteropServices_SafeMemoryHandle_1_IsInvalid">IsInvalid</a></td><td>
When overridden in a derived class, gets a value indicating whether the handle value is invalid.
 (Inherited from <a href="T_Vanara_InteropServices_SafeMemoryHandle_1">SafeMemoryHandle(TMem)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Vanara_InteropServices_SafeCoTaskMemHandle_Null">Null</a></td><td>
Represents a NULL memory pointer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_InteropServices_SafeMemoryHandle_1_Size">Size</a></td><td>
Gets the size of the allocated memory block.
 (Inherited from <a href="T_Vanara_InteropServices_SafeMemoryHandle_1">SafeMemoryHandle(TMem)</a>.)</td></tr></table>&nbsp;
<a href="#safecotaskmemhandle-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_SafeMemoryHandleExt_1_AddSubReference">AddSubReference</a></td><td>
Adds reference to other SafeMemoryHandle objects, the pointer to which are referred to by this object. This is to ensure that such objects being referred to wouldn't be unreferenced until this object is active. For e.g. when this object is an array of pointers to other objects
 (Inherited from <a href="T_Vanara_InteropServices_SafeMemoryHandleExt_1">SafeMemoryHandleExt(TMem)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/k296d386" target="_blank">Close</a></td><td>
Marks the handle for releasing and freeing resources.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_InteropServices_SafeCoTaskMemHandle_CreateFromList__1">CreateFromList(T)</a></td><td>
Allocates from unmanaged memory to represent a structure with a variable length array at the end and marshal these structure elements. It is the callers responsibility to marshal what precedes the trailing array into the unmanaged memory. ONLY structures with attribute StructLayout of LayoutKind.Sequential are supported.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_InteropServices_SafeCoTaskMemHandle_CreateFromStringList">CreateFromStringList</a></td><td>
Allocates from unmanaged memory sufficient memory to hold an array of strings.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_InteropServices_SafeCoTaskMemHandle_CreateFromStructure__1">CreateFromStructure(T)</a></td><td>
Allocates from unmanaged memory sufficient memory to hold an object of type T.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/a1cssf5t" target="_blank">DangerousAddRef</a></td><td>
Manually increments the reference counter on <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a> instances.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/277heftx" target="_blank">DangerousGetHandle</a></td><td>
Returns the value of the <a href="http://msdn2.microsoft.com/en-us/library/exzskf0s" target="_blank">handle</a> field.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/k2ba91w2" target="_blank">DangerousRelease</a></td><td>
Manually decrements the reference counter on a <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a> instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4h5yzadk" target="_blank">Dispose()</a></td><td>
Releases all resources used by the <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a> class.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms146715" target="_blank">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a> class specifying whether to perform a normal dispose operation.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/f967bh71" target="_blank">Finalize</a></td><td>
Frees all resources associated with the handle.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Vanara_InteropServices_SafeMemoryHandleExt_1_ReleaseHandle">ReleaseHandle</a></td><td>
When overridden in a derived class, executes the code required to free the handle.
 (Inherited from <a href="T_Vanara_InteropServices_SafeMemoryHandleExt_1">SafeMemoryHandleExt(TMem)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/9s47xzk4" target="_blank">SetHandle</a></td><td>
Sets the handle to the specified pre-existing handle.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/18fth6d8" target="_blank">SetHandleAsInvalid</a></td><td>
Marks a handle as no longer used.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_SafeMemoryHandleExt_1_ToArray__1">ToArray(T)</a></td><td>
Extracts an array of structures of *T* containing *count* items.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>This call can cause memory exceptions if the pointer does not have sufficient allocated memory to retrieve all the structures.</td></tr></table>&nbsp;
(Inherited from <a href="T_Vanara_InteropServices_SafeMemoryHandleExt_1">SafeMemoryHandleExt(TMem)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_SafeMemoryHandleExt_1_ToEnumerable__1">ToEnumerable(T)</a></td><td>
Extracts an enumeration of structures of *T* containing *count* items.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>This call can cause memory exceptions if the pointer does not have sufficient allocated memory to retrieve all the structures.</td></tr></table>&nbsp;
(Inherited from <a href="T_Vanara_InteropServices_SafeMemoryHandleExt_1">SafeMemoryHandleExt(TMem)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString()</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_SafeMemoryHandleExt_1_ToString">ToString(Int32, CharSet)</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents this instance.
 (Inherited from <a href="T_Vanara_InteropServices_SafeMemoryHandleExt_1">SafeMemoryHandleExt(TMem)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_SafeMemoryHandleExt_1_ToStringEnum_1">ToStringEnum(CharSet, Int32)</a></td><td>
Gets an enumerated list of strings from a block of unmanaged memory where each string is separated by a single '\0' character and is terminated by two '\0' characters.
 (Inherited from <a href="T_Vanara_InteropServices_SafeMemoryHandleExt_1">SafeMemoryHandleExt(TMem)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_SafeMemoryHandleExt_1_ToStringEnum">ToStringEnum(Int32, CharSet, Int32)</a></td><td>
Returns an enumeration of strings from memory where each string is pointed to by a preceding list of pointers of length *count*.
 (Inherited from <a href="T_Vanara_InteropServices_SafeMemoryHandleExt_1">SafeMemoryHandleExt(TMem)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_SafeMemoryHandleExt_1_ToStructure__1">ToStructure(T)</a></td><td>
Marshals data from this block of memory to a newly allocated managed object of the type specified by a generic type parameter.
 (Inherited from <a href="T_Vanara_InteropServices_SafeMemoryHandleExt_1">SafeMemoryHandleExt(TMem)</a>.)</td></tr></table>&nbsp;
<a href="#safecotaskmemhandle-class">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_InteropServices_SafeCoTaskMemHandle_op_Implicit">Implicit(IntPtr to SafeCoTaskMemHandle)</a></td><td>
Converts an <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> to a SafeCoTaskMemHandle where it owns the reference.</td></tr></table>&nbsp;
<a href="#safecotaskmemhandle-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="http://msdn2.microsoft.com/en-us/library/exzskf0s" target="_blank">handle</a></td><td>
Specifies the handle to be wrapped.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_Vanara_InteropServices_SafeMemoryHandle_1_sz">sz</a></td><td>
The number of bytes currently allocated.
 (Inherited from <a href="T_Vanara_InteropServices_SafeMemoryHandle_1">SafeMemoryHandle(TMem)</a>.)</td></tr></table>&nbsp;
<a href="#safecotaskmemhandle-class">Back to Top</a>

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
<a href="#safecotaskmemhandle-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">System.Runtime.InteropServices.SafeHandle</a><br />