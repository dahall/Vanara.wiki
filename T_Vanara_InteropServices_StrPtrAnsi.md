# StrPtrAnsi Structure
 

The StrPtr structure represents a LPWSTR.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public struct StrPtrAnsi
```

**VB**<br />
``` VB
Public Structure StrPtrAnsi
```

The StrPtrAnsi type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_StrPtrAnsi__ctor">StrPtrAnsi(String)</a></td><td>
Initializes a new instance of the StrPtrAnsi struct.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_StrPtrAnsi__ctor_1">StrPtrAnsi(UInt32)</a></td><td>
Initializes a new instance of the StrPtrAnsi struct.</td></tr></table>&nbsp;
<a href="#strptransi-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_InteropServices_StrPtrAnsi_IsNull">IsNull</a></td><td>
Gets a value indicating whether this instance is equivalent to null pointer or void*.</td></tr></table>&nbsp;
<a href="#strptransi-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_StrPtrAnsi_Assign">Assign(String)</a></td><td>
Assigns a new string value to the pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_StrPtrAnsi_Assign_1">Assign(String, UInt32)</a></td><td>
Assigns a new string value to the pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_StrPtrAnsi_AssignConstant">AssignConstant</a></td><td>
Assigns an integer to the pointer for uses such as LPSTR_TEXTCALLBACK.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">Equals</a></td><td>
Indicates whether this instance and a specified object are equal.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_StrPtrAnsi_Free">Free</a></td><td>
Frees the unmanaged string memory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_StrPtrAnsi_ToString">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#strptransi-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_InteropServices_StrPtrAnsi_op_Explicit">Explicit(StrPtrAnsi to IntPtr)</a></td><td>
Performs an explicit conversion from StrPtrAnsi to <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_InteropServices_StrPtrAnsi_op_Implicit">Implicit(StrPtrAnsi to String)</a></td><td>
Performs an implicit conversion from StrPtrAnsi to <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>.</td></tr></table>&nbsp;
<a href="#strptransi-structure">Back to Top</a>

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
<a href="#strptransi-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />