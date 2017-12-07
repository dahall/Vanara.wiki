# ISafeMemoryHandle Interface
 

Interface for classes that support safe memory pointers.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public interface ISafeMemoryHandle
```

**VB**<br />
``` VB
Public Interface ISafeMemoryHandle
```

The ISafeMemoryHandle type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_InteropServices_ISafeMemoryHandle_IsInvalid">IsInvalid</a></td><td>
Gets a value indicating whether the handle value is invalid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_InteropServices_ISafeMemoryHandle_Size">Size</a></td><td>
Gets the size of the allocated memory block.</td></tr></table>&nbsp;
<a href="#isafememoryhandle-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_ISafeMemoryHandle_AddSubReference">AddSubReference</a></td><td>
Adds reference to other SafeMemoryHandle objects, the pointer to which are referred to by this object. This is to ensure that such objects being referred to wouldn't be unreferenced until this object is active. For e.g. when this object is an array of pointers to other objects</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_ISafeMemoryHandle_DangerousGetHandle">DangerousGetHandle</a></td><td>
Returns the instance as an <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>. This is a dangerous call as the value is mutable.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_ISafeMemoryHandle_ToArray__1">ToArray(T)</a></td><td>
Extracts an array of structures of *T* containing *count* items.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>This call can cause memory exceptions if the pointer does not have sufficient allocated memory to retrieve all the structures.</td></tr></table></td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_ISafeMemoryHandle_ToEnumerable__1">ToEnumerable(T)</a></td><td>
Extracts an enumeration of structures of *T* containing *count* items.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>This call can cause memory exceptions if the pointer does not have sufficient allocated memory to retrieve all the structures.</td></tr></table></td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_ISafeMemoryHandle_ToString">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents this instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_ISafeMemoryHandle_ToStringEnum_1">ToStringEnum(CharSet, Int32)</a></td><td>
Gets an enumerated list of strings from a block of unmanaged memory where each string is separated by a single '\0' character and is terminated by two '\0' characters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_ISafeMemoryHandle_ToStringEnum">ToStringEnum(Int32, CharSet, Int32)</a></td><td>
Returns an enumeration of strings from memory where each string is pointed to by a preceding list of pointers of length *count*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_ISafeMemoryHandle_ToStructure__1">ToStructure(T)</a></td><td>
Marshals data from this block of memory to a newly allocated managed object of the type specified by a generic type parameter.</td></tr></table>&nbsp;
<a href="#isafememoryhandle-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />