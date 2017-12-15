# InteropExtensions Class
 

Extension methods for System.Runtime.InteropServices.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Vanara.Extensions.InteropExtensions<br />
**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static class InteropExtensions
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public NotInheritable Class InteropExtensions
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/Extensions/InteropExtensions.cs" title="View the source code">View Source</a><br />
The InteropExtensions type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_InteropExtensions_GetNulledPtrArrayLength">GetNulledPtrArrayLength</a></td><td>
Gets the length of a null terminated array of pointers.
&nbsp;<table><tr><th>![Caution](media/AlertCaution.png) Caution</th></tr><tr><td>This is a very dangerous function and can result in memory access errors if the *lptr* does not point to a null-terminated array of pointers.</td></tr></table></td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_InteropExtensions_IsBlittable">IsBlittable</a></td><td>
Determines whether this type is formatted or blittable.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_InteropExtensions_IsNullable">IsNullable</a></td><td>
Determines whether this type is nullable (derived from <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable(T)</a>).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_InteropExtensions_MarshalToPtr">MarshalToPtr(IEnumerable(String), StringListPackMethod, Func(Int32, IntPtr), Int32, CharSet, Int32)</a></td><td>
Marshals data from a managed list of strings to an unmanaged block of memory allocated by the *memAlloc* method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_InteropExtensions_MarshalToPtr__1_1">MarshalToPtr(T)(IEnumerable(T), IntPtr, Int32)</a></td><td>
Marshals data from a managed list of specified type to a pre-allocated unmanaged block of memory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_InteropExtensions_MarshalToPtr__1">MarshalToPtr(T)(IEnumerable(T), Func(Int32, IntPtr), Int32, Int32)</a></td><td>
Marshals data from a managed list of specified type to an unmanaged block of memory allocated by the *memAlloc* method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_InteropExtensions_Offset">Offset</a></td><td>
Adds an offset to the value of a pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_InteropExtensions_StructureToPtr__1">StructureToPtr(T)</a></td><td>
Marshals data from a managed object to an unmanaged block of memory that is allocated using *memAlloc*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_InteropExtensions_ToArray__1">ToArray(T)</a></td><td>
Converts an <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> that points to a C-style array into a CLI array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_InteropExtensions_ToIEnum__1">ToIEnum(T)</a></td><td>
Converts an <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> that points to a C-style array into an <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_InteropExtensions_ToInsecureString">ToInsecureString</a></td><td>
Converts a <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a> to a string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_InteropExtensions_ToIntPtr">ToIntPtr</a></td><td>
Converts a <a href="http://msdn2.microsoft.com/en-us/library/z4x00zwx" target="_blank">UIntPtr</a> to a <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_InteropExtensions_ToNullableStructure__1">ToNullableStructure(T)</a></td><td>
Converts an <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> to a structure. If pointer has no value, `null` is returned.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_InteropExtensions_ToSecureString">ToSecureString(IntPtr)</a></td><td>
Converts a pointer to an unmanaged Unicode string to a <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_InteropExtensions_ToSecureString_2">ToSecureString(String)</a></td><td>
Converts a string to a <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_InteropExtensions_ToSecureString_1">ToSecureString(IntPtr, Int32)</a></td><td>
Converts a pointer to an unmanaged Unicode string of a specified length to a <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_InteropExtensions_ToStringEnum_1">ToStringEnum(IntPtr, CharSet, Int32)</a></td><td>
Gets an enumerated list of strings from a block of unmanaged memory where each string is separated by a single '\0' character and is terminated by two '\0' characters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_InteropExtensions_ToStringEnum">ToStringEnum(IntPtr, Int32, CharSet, Int32)</a></td><td>
Returns an enumeration of strings from memory where each string is pointed to by a preceding list of pointers of length *count*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_InteropExtensions_ToStructure__1">ToStructure(T)(IntPtr)</a></td><td>
Marshals data from an unmanaged block of memory to a newly allocated managed object of the type specified by a generic type parameter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_InteropExtensions_ToStructure__1_1">ToStructure(T)(IntPtr, T)</a></td><td>
Marshals data from an unmanaged block of memory to a managed object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_InteropExtensions_ToUIntPtr">ToUIntPtr</a></td><td>
Converts a <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> to a <a href="http://msdn2.microsoft.com/en-us/library/z4x00zwx" target="_blank">UIntPtr</a>.</td></tr></table>&nbsp;
<a href="#interopextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />