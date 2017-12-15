# SafeResourceId Class
 

Represents a system resource name that can identify as a string, integer, or pointer.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/9tcc8a46" target="_blank">System.Runtime.ConstrainedExecution.CriticalFinalizerObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">System.Runtime.InteropServices.SafeHandle</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/s07831kw" target="_blank">Microsoft.Win32.SafeHandles.SafeHandleZeroOrMinusOneIsInvalid</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Vanara_InteropServices_GenericSafeHandle">Vanara.InteropServices.GenericSafeHandle</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Vanara.PInvoke.SafeResourceId<br />
**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public sealed class SafeResourceId : GenericSafeHandle, 
	IEquatable<string>, IEquatable<int>, IEquatable<SafeResourceId>, 
	IEquatable<IntPtr>
```

**VB**<br />
``` VB
Public NotInheritable Class SafeResourceId
	Inherits GenericSafeHandle
	Implements IEquatable(Of String), IEquatable(Of Integer), 
	IEquatable(Of SafeResourceId), IEquatable(Of IntPtr)
```

The SafeResourceId type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_SafeResourceId__ctor">SafeResourceId(Int32)</a></td><td>
Initializes a new instance of the SafeResourceId class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_SafeResourceId__ctor_1">SafeResourceId(IntPtr)</a></td><td>
Initializes a new instance of the SafeResourceId class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_SafeResourceId__ctor_2">SafeResourceId(String)</a></td><td>
Initializes a new instance of the SafeResourceId class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_SafeResourceId__ctor_3">SafeResourceId(ResourceType)</a></td><td>
Initializes a new instance of the SafeResourceId class.</td></tr></table>&nbsp;
<a href="#saferesourceid-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/k25x6640" target="_blank">IsClosed</a></td><td>
Gets a value indicating whether the handle is closed.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_PInvoke_SafeResourceId_IsInvalid">IsInvalid</a></td><td>
When overridden in a derived class, gets a value indicating whether the handle value is invalid.
 (Overrides <a href="P_Vanara_InteropServices_GenericSafeHandle_IsInvalid">GenericSafeHandle.IsInvalid</a>.)</td></tr></table>&nbsp;
<a href="#saferesourceid-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/k296d386" target="_blank">Close</a></td><td>
Marks the handle for releasing and freeing resources.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/a1cssf5t" target="_blank">DangerousAddRef</a></td><td>
Manually increments the reference counter on <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a> instances.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/277heftx" target="_blank">DangerousGetHandle</a></td><td>
Returns the value of the <a href="http://msdn2.microsoft.com/en-us/library/exzskf0s" target="_blank">handle</a> field.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/k2ba91w2" target="_blank">DangerousRelease</a></td><td>
Manually decrements the reference counter on a <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a> instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4h5yzadk" target="_blank">Dispose</a></td><td>
Releases all resources used by the <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a> class.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_SafeResourceId_Equals">Equals(Int32)</a></td><td>
Indicates whether the current object is equal to another object of the same type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_SafeResourceId_Equals_1">Equals(IntPtr)</a></td><td>
Indicates whether the current object is equal to another object of the same type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_SafeResourceId_Equals_2">Equals(Object)</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, is equal to this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_SafeResourceId_Equals_3">Equals(String)</a></td><td>
Indicates whether the current object is equal to another object of the same type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_SafeResourceId_Equals_4">Equals(SafeResourceId)</a></td><td>
Indicates whether the current object is equal to another object of the same type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_SafeResourceId_GetHashCode">GetHashCode</a></td><td>
Returns a hash code for this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/18fth6d8" target="_blank">SetHandleAsInvalid</a></td><td>
Marks a handle as no longer used.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_SafeResourceId_ToString">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#saferesourceid-class">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_PInvoke_SafeResourceId_op_Implicit">Implicit(Int32 to SafeResourceId)</a></td><td>
Performs an implicit conversion from <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a> to SafeResourceId.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_PInvoke_SafeResourceId_op_Implicit_1">Implicit(IntPtr to SafeResourceId)</a></td><td>
Performs an implicit conversion from <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> to SafeResourceId.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_PInvoke_SafeResourceId_op_Implicit_2">Implicit(String to SafeResourceId)</a></td><td>
Performs an implicit conversion from <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> to SafeResourceId.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_PInvoke_SafeResourceId_op_Implicit_3">Implicit(ResourceType to SafeResourceId)</a></td><td>
Performs an implicit conversion from <a href="T_Vanara_PInvoke_ResourceType">ResourceType</a> to SafeResourceId.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_PInvoke_SafeResourceId_op_Implicit_4">Implicit(SafeResourceId to Int32)</a></td><td>
Performs an implicit conversion from SafeResourceId to <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_PInvoke_SafeResourceId_op_Implicit_5">Implicit(SafeResourceId to IntPtr)</a></td><td>
Performs an implicit conversion from SafeResourceId to <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_PInvoke_SafeResourceId_op_Implicit_6">Implicit(SafeResourceId to String)</a></td><td>
Performs an implicit conversion from SafeResourceId to <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>.</td></tr></table>&nbsp;
<a href="#saferesourceid-class">Back to Top</a>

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
<a href="#saferesourceid-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">System.Runtime.InteropServices.SafeHandle</a><br />