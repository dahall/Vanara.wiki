# GraphicsExtension.SmartBitmapLock Class
 

A self-disposing LockBits class for Bitmaps.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Vanara.Extensions.GraphicsExtension.SmartBitmapLock<br />
**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public class SmartBitmapLock : IDisposable, 
	IEnumerable<Color>, IEnumerable
```

**VB**<br />
``` VB
Public Class SmartBitmapLock
	Implements IDisposable, IEnumerable(Of Color), 
	IEnumerable
```

<a href="https://github.com/dahall/Vanara/blob/master/src/WIndows.Forms/Extensions/GraphicsExtension.cs" title="View the source code">View Source</a><br />
The GraphicsExtension.SmartBitmapLock type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Extensions_GraphicsExtension_SmartBitmapLock__ctor">GraphicsExtension.SmartBitmapLock</a></td><td>
Initializes a new instance of the GraphicsExtension.SmartBitmapLock class.</td></tr></table>&nbsp;
<a href="#graphicsextension.smartbitmaplock-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Extensions_GraphicsExtension_SmartBitmapLock_ByteLength">ByteLength</a></td><td>
Gets the number of bytes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Extensions_GraphicsExtension_SmartBitmapLock_Item">Item(Int32)</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">Color</a> at the specified index.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Extensions_GraphicsExtension_SmartBitmapLock_Item_1">Item(Int32, Int32)</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">Color</a> at the specified row and column.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Extensions_GraphicsExtension_SmartBitmapLock_Length">Length</a></td><td>
Gets the number of values available from the indexer.</td></tr></table>&nbsp;
<a href="#graphicsextension.smartbitmaplock-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Extensions_GraphicsExtension_SmartBitmapLock_Dispose">Dispose</a></td><td>
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Vanara_Extensions_GraphicsExtension_SmartBitmapLock_Finalize">Finalize</a></td><td>
Finalizes an instance of the GraphicsExtension.SmartBitmapLock class.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Extensions_GraphicsExtension_SmartBitmapLock_GetEnumerator">GetEnumerator</a></td><td>
Returns an enumerator that iterates through the collection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Extensions_GraphicsExtension_SmartBitmapLock_ToBitmap">ToBitmap</a></td><td>
Creates a new bitmap from the current bits.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Extensions_GraphicsExtension_SmartBitmapLock_ToString">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#graphicsextension.smartbitmaplock-class">Back to Top</a>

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
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_InteropExtensions_MarshalToPtr__1_1">MarshalToPtr(Color)(IntPtr, Int32)</a></td><td>Overloaded.  
Marshals data from a managed list of specified type to a pre-allocated unmanaged block of memory.
 (Defined by <a href="T_Vanara_Extensions_InteropExtensions">InteropExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_InteropExtensions_MarshalToPtr__1">MarshalToPtr(Color)(Func(Int32, IntPtr), Int32, Int32)</a></td><td>Overloaded.  
Marshals data from a managed list of specified type to an unmanaged block of memory allocated by the *memAlloc* method.
 (Defined by <a href="T_Vanara_Extensions_InteropExtensions">InteropExtensions</a>.)</td></tr></table>&nbsp;
<a href="#graphicsextension.smartbitmaplock-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">System.IDisposable</a><br />