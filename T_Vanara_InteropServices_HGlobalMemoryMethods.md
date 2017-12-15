# HGlobalMemoryMethods Class
 

Unmanaged memory methods for HGlobal.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Vanara.InteropServices.HGlobalMemoryMethods<br />
**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public sealed class HGlobalMemoryMethods : IMemoryMethods
```

**VB**<br />
``` VB
Public NotInheritable Class HGlobalMemoryMethods
	Implements IMemoryMethods
```

The HGlobalMemoryMethods type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_InteropServices_HGlobalMemoryMethods__ctor">HGlobalMemoryMethods</a></td><td>
Initializes a new instance of the HGlobalMemoryMethods class</td></tr></table>&nbsp;
<a href="#hglobalmemorymethods-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_InteropServices_HGlobalMemoryMethods_AllocMem">AllocMem</a></td><td>
Gets the allocation method.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_InteropServices_HGlobalMemoryMethods_AllocSecureStringAnsi">AllocSecureStringAnsi</a></td><td>
Gets the Ansi <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a> allocation method.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_InteropServices_HGlobalMemoryMethods_AllocSecureStringUni">AllocSecureStringUni</a></td><td>
Gets the Unicode <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a> allocation method.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_InteropServices_HGlobalMemoryMethods_AllocStringAnsi">AllocStringAnsi</a></td><td>
Gets the Ansi string allocation method.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_InteropServices_HGlobalMemoryMethods_AllocStringUni">AllocStringUni</a></td><td>
Gets the Unicode string allocation method.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_InteropServices_HGlobalMemoryMethods_FreeMem">FreeMem</a></td><td>
Gets the free method.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_InteropServices_HGlobalMemoryMethods_FreeSecureStringAnsi">FreeSecureStringAnsi</a></td><td>
Gets the Ansi <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a> free method.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_InteropServices_HGlobalMemoryMethods_FreeSecureStringUni">FreeSecureStringUni</a></td><td>
Gets the Unicode <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a> free method.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_InteropServices_HGlobalMemoryMethods_ReAllocMem">ReAllocMem</a></td><td>
Gets the reallocation method.</td></tr></table>&nbsp;
<a href="#hglobalmemorymethods-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#hglobalmemorymethods-class">Back to Top</a>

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
<a href="#hglobalmemorymethods-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br /><a href="T_Vanara_InteropServices_IMemoryMethods">Vanara.InteropServices.IMemoryMethods</a><br />