# PRECT Class
 

Defines the coordinates of the upper-left and lower-right corners of a rectangle.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Vanara.PInvoke.PRECT<br />
**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public class PRECT : IEquatable<PRECT>, 
	IEquatable<RECT>, IEquatable<Rectangle>
```

**VB**<br />
``` VB
Public Class PRECT
	Implements IEquatable(Of PRECT), IEquatable(Of RECT), 
	IEquatable(Of Rectangle)
```

The PRECT type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_PRECT__ctor">PRECT()</a></td><td>
Initializes a new instance of the PRECT class with all values set to 0.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_PRECT__ctor_1">PRECT(Rectangle)</a></td><td>
Initializes a new instance of the PRECT class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_PRECT__ctor_2">PRECT(Int32, Int32, Int32, Int32)</a></td><td>
Initializes a new instance of the PRECT class.</td></tr></table>&nbsp;
<a href="#prect-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_PInvoke_PRECT_bottom">bottom</a></td><td>
he y-coordinate of the lower-right corner of the rectangle.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_PInvoke_PRECT_Height">Height</a></td><td>
Gets or sets the height of this PRECT structure.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_PInvoke_PRECT_IsEmpty">IsEmpty</a></td><td>
Tests whether all numeric properties of this <a href="T_Vanara_PInvoke_RECT">RECT</a> have values of zero.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_PInvoke_PRECT_left">left</a></td><td>
The x-coordinate of the upper-left corner of the rectangle.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_PInvoke_PRECT_Location">Location</a></td><td>
Gets or sets the coordinates of the upper-left corner of this PRECT structure.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_PInvoke_PRECT_right">right</a></td><td>
he x-coordinate of the lower-right corner of the rectangle.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_PInvoke_PRECT_Size">Size</a></td><td>
Gets or sets the size of this PRECT structure.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_PInvoke_PRECT_top">top</a></td><td>
The y-coordinate of the upper-left corner of the rectangle.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_PInvoke_PRECT_Width">Width</a></td><td>
Gets or sets the width of this PRECT structure.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_PInvoke_PRECT_X">X</a></td><td>
Gets or sets the x-coordinate of the upper-left corner of this PRECT structure.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_PInvoke_PRECT_Y">Y</a></td><td>
Gets or sets the y-coordinate of the upper-left corner of this PRECT structure.</td></tr></table>&nbsp;
<a href="#prect-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_PRECT_Equals">Equals(Rectangle)</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">Rectangle</a>, is equal to this instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_PRECT_Equals_1">Equals(Object)</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, is equal to this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_PRECT_Equals_2">Equals(PRECT)</a></td><td>
Determines whether the specified PRECT, is equal to this instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_PRECT_Equals_3">Equals(RECT)</a></td><td>
Determines whether the specified <a href="T_Vanara_PInvoke_RECT">RECT</a>, is equal to this instance.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_PRECT_GetHashCode">GetHashCode</a></td><td>
Returns a hash code for this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_PInvoke_PRECT_ToString">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#prect-class">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_PInvoke_PRECT_op_Equality">Equality</a></td><td>
Implements the operator ==.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_PInvoke_PRECT_op_Implicit">Implicit(Rectangle to PRECT)</a></td><td>
Performs an implicit conversion from <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">Rectangle</a> to PRECT.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_PInvoke_PRECT_op_Implicit_1">Implicit(Nullable(Rectangle) to PRECT)</a></td><td>
Performs an implicit conversion from <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable(T)</a> to PRECT.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_PInvoke_PRECT_op_Implicit_2">Implicit(PRECT to Rectangle)</a></td><td>
Performs an implicit conversion from PRECT to <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">Rectangle</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_PInvoke_PRECT_op_Implicit_3">Implicit(RECT to PRECT)</a></td><td>
Performs an implicit conversion from <a href="T_Vanara_PInvoke_RECT">RECT</a> to PRECT.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_PInvoke_PRECT_op_Inequality">Inequality</a></td><td>
Implements the operator !=.</td></tr></table>&nbsp;
<a href="#prect-class">Back to Top</a>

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
<a href="#prect-class">Back to Top</a>

## Remarks
By convention, the right and bottom edges of the rectangle are normally considered exclusive. In other words, the pixel whose coordinates are ( right, bottom ) lies immediately outside of the rectangle. For example, when RECT is passed to the FillRect function, the rectangle is filled up to, but not including, the right column and bottom row of pixels. This structure is identical to the RECT structure.

## See Also


#### Reference
<a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />