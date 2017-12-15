# ResourceId Structure
 

Helper structure to use for a pointer that can morph into a string, pointer or integer.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public struct ResourceId : IEquatable<string>, 
	IEquatable<IntPtr>, IEquatable<int>, IEquatable<ResourceId>
```

**VB**<br />
``` VB
Public Structure ResourceId
	Implements IEquatable(Of String), IEquatable(Of IntPtr), 
	IEquatable(Of Integer), IEquatable(Of ResourceId)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/ResourceId.cs" title="View the source code">View Source</a><br />
The ResourceId type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_PInvoke_ResourceId_id">id</a></td><td>
Gets or sets an integer identifier.</td></tr></table>&nbsp;
<a href="#resourceid-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_ResourceId_Equals">Equals</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, is equal to this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_ResourceId_GetHashCode">GetHashCode</a></td><td>
Returns a hash code for this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_ResourceId_ToString">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#resourceid-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_PInvoke_ResourceId_op_Implicit">Implicit(Int32 to ResourceId)</a></td><td>
Performs an implicit conversion from <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a> to ResourceId.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_PInvoke_ResourceId_op_Implicit_1">Implicit(IntPtr to ResourceId)</a></td><td>
Performs an implicit conversion from <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> to ResourceId.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_PInvoke_ResourceId_op_Implicit_2">Implicit(String to ResourceId)</a></td><td>
Performs an implicit conversion from <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> to ResourceId.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_PInvoke_ResourceId_op_Implicit_3">Implicit(ResourceId to Int32)</a></td><td>
Performs an implicit conversion from ResourceId to <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_PInvoke_ResourceId_op_Implicit_4">Implicit(ResourceId to IntPtr)</a></td><td>
Performs an implicit conversion from ResourceId to <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_PInvoke_ResourceId_op_Implicit_5">Implicit(ResourceId to String)</a></td><td>
Performs an implicit conversion from ResourceId to <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_PInvoke_ResourceId_op_Implicit_6">Implicit(ResourceType to ResourceId)</a></td><td>
Performs an implicit conversion from <a href="T_Vanara_PInvoke_ResourceType">ResourceType</a> to ResourceId.</td></tr></table>&nbsp;
<a href="#resourceid-structure">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_ResourceId_name">name</a></td><td>
The name</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Vanara_PInvoke_ResourceId_Null">Null</a></td><td>
Represent a NULL value.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Vanara_PInvoke_ResourceId_ptr">ptr</a></td><td>
The PTR</td></tr></table>&nbsp;
<a href="#resourceid-structure">Back to Top</a>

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
<a href="#resourceid-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />