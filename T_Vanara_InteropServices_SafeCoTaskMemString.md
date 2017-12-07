# SafeCoTaskMemString Class
 

Safely handles an unmanaged memory allocated Unicode string.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/9tcc8a46" target="_blank">System.Runtime.ConstrainedExecution.CriticalFinalizerObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">System.Runtime.InteropServices.SafeHandle</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/s07831kw" target="_blank">Microsoft.Win32.SafeHandles.SafeHandleZeroOrMinusOneIsInvalid</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Vanara.InteropServices.SafeCoTaskMemString<br />
**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public class SafeCoTaskMemString : SafeHandleZeroOrMinusOneIsInvalid
```

**VB**<br />
``` VB
Public Class SafeCoTaskMemString
	Inherits SafeHandleZeroOrMinusOneIsInvalid
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/SafeCoTaskMemString.cs" title="View the source code">View Source</a><br />
The SafeCoTaskMemString type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_SafeCoTaskMemString__ctor">SafeCoTaskMemString(Int32, CharSet)</a></td><td>
Initializes a new instance of the SafeCoTaskMemString class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_SafeCoTaskMemString__ctor_1">SafeCoTaskMemString(SecureString, CharSet)</a></td><td>
Initializes a new instance of the SafeCoTaskMemString class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_SafeCoTaskMemString__ctor_2">SafeCoTaskMemString(String, CharSet)</a></td><td>
Initializes a new instance of the SafeCoTaskMemString class.</td></tr></table>&nbsp;
<a href="#safecotaskmemstring-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_InteropServices_SafeCoTaskMemString_Capacity">Capacity</a></td><td>
Gets the number of allocated bytes or -1 if the size is unknown (for example if it is holding a <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_InteropServices_SafeCoTaskMemString_CharCapacity">CharCapacity</a></td><td>
Gets the number of allocated characters or -1 if the size is unknown (for example if it is holding a <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/k25x6640" target="_blank">IsClosed</a></td><td>
Gets a value indicating whether the handle is closed.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/15b8sk08" target="_blank">IsInvalid</a></td><td>
Gets a value that indicates whether the handle is invalid.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/s07831kw" target="_blank">SafeHandleZeroOrMinusOneIsInvalid</a>.)</td></tr></table>&nbsp;
<a href="#safecotaskmemstring-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/k296d386" target="_blank">Close</a></td><td>
Marks the handle for releasing and freeing resources.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/a1cssf5t" target="_blank">DangerousAddRef</a></td><td>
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
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Vanara_InteropServices_SafeCoTaskMemString_ReleaseHandle">ReleaseHandle</a></td><td>
When overridden in a derived class, executes the code required to free the handle.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/22ywedf6" target="_blank">SafeHandle.ReleaseHandle()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/9s47xzk4" target="_blank">SetHandle</a></td><td>
Sets the handle to the specified pre-existing handle.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/18fth6d8" target="_blank">SetHandleAsInvalid</a></td><td>
Marks a handle as no longer used.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_SafeCoTaskMemString_ToString">ToString</a></td><td>
Returns the string value held by this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#safecotaskmemstring-class">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_InteropServices_SafeCoTaskMemString_op_Explicit">Explicit(SafeCoTaskMemString to IntPtr)</a></td><td>
Returns the value of the <a href="http://msdn2.microsoft.com/en-us/library/exzskf0s" target="_blank">handle</a> field.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_InteropServices_SafeCoTaskMemString_op_Implicit">Implicit(SafeCoTaskMemString to String)</a></td><td>
Returns the string value held by a SafeCoTaskMemString.</td></tr></table>&nbsp;
<a href="#safecotaskmemstring-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="http://msdn2.microsoft.com/en-us/library/exzskf0s" target="_blank">handle</a></td><td>
Specifies the handle to be wrapped.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/7s3yckbh" target="_blank">SafeHandle</a>.)</td></tr></table>&nbsp;
<a href="#safecotaskmemstring-class">Back to Top</a>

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
<a href="#safecotaskmemstring-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/s07831kw" target="_blank">Microsoft.Win32.SafeHandles.SafeHandleZeroOrMinusOneIsInvalid</a><br />