# SafeByteArray Class
 

An safe unmanaged array of bytes allocated on the global heap.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/9tcc8a46" target="_blank">System.Runtime.ConstrainedExecution.CriticalFinalizerObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">System.Runtime.InteropServices.SafeHandle</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Vanara_InteropServices_SafeMemoryHandle_1">Vanara.InteropServices.SafeMemoryHandle</a>(<a href="T_Vanara_InteropServices_CoTaskMemoryMethods">CoTaskMemoryMethods</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Vanara.InteropServices.SafeByteArray<br />
**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public class SafeByteArray : SafeMemoryHandle<CoTaskMemoryMethods>, 
	IList<byte>, ICollection<byte>, IEnumerable<byte>, 
	IEnumerable, ICloneable, IList, ICollection, IStructuralComparable, 
	IStructuralEquatable
```

**VB**<br />
``` VB
Public Class SafeByteArray
	Inherits SafeMemoryHandle(Of CoTaskMemoryMethods)
	Implements IList(Of Byte), ICollection(Of Byte), 
	IEnumerable(Of Byte), IEnumerable, ICloneable, IList, 
	ICollection, IStructuralComparable, IStructuralEquatable
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/SafeByteArray.cs" title="View the source code">View Source</a><br />
The SafeByteArray type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_SafeByteArray__ctor">SafeByteArray(Byte[])</a></td><td>
Initializes a new instance of the SafeByteArray class from a copy of a managed byte array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_SafeByteArray__ctor_1">SafeByteArray(Int32)</a></td><td>
Initializes a new instance of the SafeByteArray class and allocates *byteCount* bytes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_SafeByteArray__ctor_2">SafeByteArray(SafeByteArray)</a></td><td>
Initializes a new instance of the SafeByteArray class by copying the bytes from another unmanaged array.</td></tr></table>&nbsp;
<a href="#safebytearray-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_InteropServices_SafeByteArray_Count">Count</a></td><td>
Gets the number of elements contained in the ICollection(T).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/k25x6640" target="_blank">IsClosed</a></td><td>
Gets a value indicating whether the handle is closed.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_InteropServices_SafeMemoryHandle_1_IsInvalid">IsInvalid</a></td><td>
When overridden in a derived class, gets a value indicating whether the handle value is invalid.
 (Inherited from <a href="T_Vanara_InteropServices_SafeMemoryHandle_1">SafeMemoryHandle(TMem)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_InteropServices_SafeByteArray_IsReadOnly">IsReadOnly</a></td><td>
Gets a value indicating whether the ICollection(T) is read-only.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_InteropServices_SafeByteArray_Item">Item</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a> at the specified index.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_InteropServices_SafeMemoryHandle_1_Size">Size</a></td><td>
Gets the size of the allocated memory block.
 (Inherited from <a href="T_Vanara_InteropServices_SafeMemoryHandle_1">SafeMemoryHandle(TMem)</a>.)</td></tr></table>&nbsp;
<a href="#safebytearray-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_SafeByteArray_Clear">Clear</a></td><td>
Removes all items from the ICollection(T).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_SafeByteArray_Clone">Clone</a></td><td>
Creates a new object that is a copy of the current instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/k296d386" target="_blank">Close</a></td><td>
Marks the handle for releasing and freeing resources.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_SafeByteArray_Contains">Contains</a></td><td>
Determines whether the ICollection(T) contains a specific value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_SafeByteArray_CopyTo">CopyTo</a></td><td>
Copies the elements of the ICollection(T) to an <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a>, starting at a particular <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/a1cssf5t" target="_blank">DangerousAddRef</a></td><td>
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
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_SafeByteArray_GetEnumerator">GetEnumerator</a></td><td>
Returns an enumerator that iterates through the collection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_SafeByteArray_IndexOf">IndexOf</a></td><td>
Determines the index of a specific item in the IList(T).</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Vanara_InteropServices_SafeMemoryHandle_1_ReleaseHandle">ReleaseHandle</a></td><td>
When overridden in a derived class, executes the code required to free the handle.
 (Inherited from <a href="T_Vanara_InteropServices_SafeMemoryHandle_1">SafeMemoryHandle(TMem)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/9s47xzk4" target="_blank">SetHandle</a></td><td>
Sets the handle to the specified pre-existing handle.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/18fth6d8" target="_blank">SetHandleAsInvalid</a></td><td>
Marks a handle as no longer used.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_SafeByteArray_ToArray">ToArray</a></td><td>
Copies unmanaged bytes to a managed byte array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_SafeByteArray_Zero">Zero</a></td><td>
Zeroes out this instance, or writes 0 to every allocated byte.</td></tr></table>&nbsp;
<a href="#safebytearray-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="http://msdn2.microsoft.com/en-us/library/exzskf0s" target="_blank">handle</a></td><td>
Specifies the handle to be wrapped.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_Vanara_InteropServices_SafeMemoryHandle_1_sz">sz</a></td><td>
The number of bytes currently allocated.
 (Inherited from <a href="T_Vanara_InteropServices_SafeMemoryHandle_1">SafeMemoryHandle(TMem)</a>.)</td></tr></table>&nbsp;
<a href="#safebytearray-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_EnumExtensions_CombineFlags__1">CombineFlags(Byte)</a></td><td>
Combines enumerated list of values into a single enumerated value.
 (Defined by <a href="T_Vanara_Extensions_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_GetPropertyValue__1">GetPropertyValue(T)</a></td><td>
Gets a named property value from an object.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_InvokeMethod">InvokeMethod(String, Object[])</a></td><td>Overloaded.  
Invokes a named method on an object with parameters and no return value.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_InvokeMethod_1">InvokeMethod(String, Type[], Object[])</a></td><td>Overloaded.  
Invokes a named method on an object with parameters and no return value.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_InvokeMethod__1">InvokeMethod(T)(String, Object[])</a></td><td>Overloaded.  
Invokes a named method on an object with parameters and no return value.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_InvokeMethod__1_1">InvokeMethod(T)(String, Type[], Object[])</a></td><td>Overloaded.  
Invokes a named method on an object with parameters and no return value.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_InteropExtensions_MarshalToPtr__1_1">MarshalToPtr(Byte)(IntPtr, Int32)</a></td><td>Overloaded.  
Marshals data from a managed list of specified type to a pre-allocated unmanaged block of memory.
 (Defined by <a href="T_Vanara_Extensions_InteropExtensions">InteropExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_InteropExtensions_MarshalToPtr__1">MarshalToPtr(Byte)(Func(Int32, IntPtr), Int32, Int32)</a></td><td>Overloaded.  
Marshals data from a managed list of specified type to an unmanaged block of memory allocated by the *memAlloc* method.
 (Defined by <a href="T_Vanara_Extensions_InteropExtensions">InteropExtensions</a>.)</td></tr></table>&nbsp;
<a href="#safebytearray-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br /><a href="http://msdn2.microsoft.com/en-us/library/hdf3zaf2" target="_blank">System.ICloneable</a><br /><a href="http://msdn2.microsoft.com/en-us/library/30ft6hw7" target="_blank">System.Collections.IList</a><br /><a href="T_Vanara_InteropServices_SafeHGlobalHandle">Vanara.InteropServices.SafeHGlobalHandle</a><br />