# TypedGlyph(*TControlDesigner*) Class
 

\[Missing <summary> documentation for "T:Vanara.Windows.Forms.Design.TypedGlyph`1"\]


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w24tc7te" target="_blank">System.Windows.Forms.Design.Behavior.Glyph</a><br />&nbsp;&nbsp;&nbsp;&nbsp;Vanara.Windows.Forms.Design.TypedGlyph(TControlDesigner)<br />
**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms_Design">Vanara.Windows.Forms.Design</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public abstract class TypedGlyph<TControlDesigner> : Glyph, 
	IDisposable
where TControlDesigner : ControlDesigner

```

**VB**<br />
``` VB
Public MustInherit Class TypedGlyph(Of TControlDesigner As ControlDesigner)
	Inherits Glyph
	Implements IDisposable
```


#### Type Parameters
&nbsp;<dl><dt>TControlDesigner</dt><dd>\[Missing <typeparam name="TControlDesigner"/> documentation for "T:Vanara.Windows.Forms.Design.TypedGlyph`1"\]</dd></dl>&nbsp;
The TypedGlyph(TControlDesigner) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Vanara_Windows_Forms_Design_TypedGlyph_1__ctor">TypedGlyph(TControlDesigner)</a></td><td>
Initializes a new instance of the TypedGlyph(TControlDesigner) class</td></tr></table>&nbsp;
<a href="#typedglyph(*tcontroldesigner*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ya8377cx" target="_blank">Behavior</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/th5thebt" target="_blank">Behavior</a> associated with the <a href="http://msdn2.microsoft.com/en-us/library/w24tc7te" target="_blank">Glyph</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w24tc7te" target="_blank">Glyph</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/8t13zzze" target="_blank">Bounds</a></td><td>
Gets the bounds of the <a href="http://msdn2.microsoft.com/en-us/library/w24tc7te" target="_blank">Glyph</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w24tc7te" target="_blank">Glyph</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_Design_TypedGlyph_1_Designer">Designer</a></td><td /></tr></table>&nbsp;
<a href="#typedglyph(*tcontroldesigner*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Forms_Design_TypedGlyph_1_Dispose">Dispose</a></td><td>
Releases all resources used by the TypedGlyph(TControlDesigner)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/keb0bf0c" target="_blank">GetHitTest</a></td><td>
Provides hit test logic.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w24tc7te" target="_blank">Glyph</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/8a6tc3fk" target="_blank">Paint</a></td><td>
Provides paint logic.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w24tc7te" target="_blank">Glyph</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/h4kebchd" target="_blank">SetBehavior(Behavior)</a></td><td>
Changes the <a href="http://msdn2.microsoft.com/en-us/library/th5thebt" target="_blank">Behavior</a> associated with the <a href="http://msdn2.microsoft.com/en-us/library/w24tc7te" target="_blank">Glyph</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w24tc7te" target="_blank">Glyph</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Forms_Design_TypedGlyph_1_SetBehavior">SetBehavior(TypedBehavior(TControlDesigner))</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#typedglyph(*tcontroldesigner*)-class">Back to Top</a>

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
<a href="#typedglyph(*tcontroldesigner*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Vanara_Windows_Forms_Design">Vanara.Windows.Forms.Design Namespace</a><br />