# EnumFlagIndexer(*TEnum*) Structure
 

Structure to use in place of a enumerated type with the <a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a> set. Allows for indexer access to flags and simplifies boolean logic.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public struct EnumFlagIndexer<TEnum> : IEquatable<TEnum>, 
	IEquatable<EnumFlagIndexer<TEnum>>, IEnumerable<TEnum>, IEnumerable
where TEnum : struct, new(), IComparable

```

**VB**<br />
``` VB
Public Structure EnumFlagIndexer(Of TEnum As {Structure, New, IComparable})
	Implements IEquatable(Of TEnum), IEquatable(Of EnumFlagIndexer(Of TEnum)), 
	IEnumerable(Of TEnum), IEnumerable
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/Extensions/EnumFlagIndexer.cs" title="View the source code">View Source</a><br />

#### Type Parameters
&nbsp;<dl><dt>TEnum</dt><dd>Must be an enumerated type or constructor will fail.</dd></dl>&nbsp;
The EnumFlagIndexer(TEnum) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Extensions_EnumFlagIndexer_1__ctor">EnumFlagIndexer(TEnum)</a></td><td>
Initializes a new instance of the EnumFlagIndexer(TEnum) struct.</td></tr></table>&nbsp;
<a href="#enumflagindexer(*tenum*)-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Extensions_EnumFlagIndexer_1_Item">Item</a></td><td>
Gets or sets the specified flag.</td></tr></table>&nbsp;
<a href="#enumflagindexer(*tenum*)-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Extensions_EnumFlagIndexer_1_Clear">Clear</a></td><td>
Clears and sets to `default(E)`.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Extensions_EnumFlagIndexer_1_Equals">Equals(Object)</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, is equal to this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Extensions_EnumFlagIndexer_1_Equals_1">Equals(TEnum)</a></td><td>
Indicates whether the current object is equal to another object of the same type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Extensions_EnumFlagIndexer_1_Equals_2">Equals(EnumFlagIndexer(TEnum))</a></td><td>
Indicates whether the current object is equal to another object of the same type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Extensions_EnumFlagIndexer_1_GetEnumerator">GetEnumerator</a></td><td>
Returns an enumerator that iterates through the collection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Extensions_EnumFlagIndexer_1_GetHashCode">GetHashCode</a></td><td>
Returns a hash code for this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Extensions_EnumFlagIndexer_1_ToString">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Extensions_EnumFlagIndexer_1_Union">Union(IEnumerable(TEnum))</a></td><td>
Unions the specified flags.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Extensions_EnumFlagIndexer_1_Union_1">Union(TEnum)</a></td><td>
Unions the specified flags.</td></tr></table>&nbsp;
<a href="#enumflagindexer(*tenum*)-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_EnumFlagIndexer_1_op_BitwiseAnd">BitwiseAnd</a></td><td>
Implements the operator &.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_EnumFlagIndexer_1_op_BitwiseOr">BitwiseOr</a></td><td>
Implements the operator |.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_EnumFlagIndexer_1_op_Equality">Equality</a></td><td>
Implements the operator ==.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_EnumFlagIndexer_1_op_Implicit">Implicit(TEnum to EnumFlagIndexer(TEnum))</a></td><td>
Implicitly converts a value of E to an instance of EnumFlagIndexer(TEnum).</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_EnumFlagIndexer_1_op_Implicit_1">Implicit(EnumFlagIndexer(TEnum) to TEnum)</a></td><td>
Implicitly converts an instance of EnumFlagIndexer(TEnum) to the value of enumerated type E.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Extensions_EnumFlagIndexer_1_op_Inequality">Inequality</a></td><td>
Implements the operator !=.</td></tr></table>&nbsp;
<a href="#enumflagindexer(*tenum*)-structure">Back to Top</a>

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
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_InteropExtensions_MarshalToPtr__1_1">MarshalToPtr(TEnum)(IntPtr, Int32)</a></td><td>Overloaded.  
Marshals data from a managed list of specified type to a pre-allocated unmanaged block of memory.
 (Defined by <a href="T_Vanara_Extensions_InteropExtensions">InteropExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_InteropExtensions_MarshalToPtr__1">MarshalToPtr(TEnum)(Func(Int32, IntPtr), Int32, Int32)</a></td><td>Overloaded.  
Marshals data from a managed list of specified type to an unmanaged block of memory allocated by the *memAlloc* method.
 (Defined by <a href="T_Vanara_Extensions_InteropExtensions">InteropExtensions</a>.)</td></tr></table>&nbsp;
<a href="#enumflagindexer(*tenum*)-structure">Back to Top</a>

## Examples

Use this structure by replacing an enumerated type field for simpler access. Instead of:

**Old way**<br />
``` C#
var fileInfo = new FileInfo(@"C:\MyFile.txt");
FileAttributes fileAttr = fileInfo.Attributes;
if ((fileAttr & FileAttributes.Hidden) != FileAttributes.Hidden)
{
   Console.WriteLine("The file is hidden. Trying to unhide now.");
   fileInfo.Attributes = (fileAttr & ~FileAttributes.Hidden);
}
```

Do this instead:

**New way**<br />
``` C#
var fileInfo = new FileInfo(@"C:\MyFile.txt");
EnumFlagIndexer<FileAttributes> fileAttr = fileInfo.Attributes;
if (fileAttr[FileAttributes.Hidden])
{
   Console.WriteLine("The file is hidden. Trying to unhide now.");
   fileAttr[FileAttributes.Hidden] = false;
   fileInfo.Attributes = fileAttr;
}
```


## See Also


#### Reference
<a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />