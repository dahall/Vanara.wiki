# TypedDesignerActionList(*TComponentDesigner*, *TComponent*) Class
 

\[Missing <summary> documentation for "T:Vanara.Windows.Forms.Design.TypedDesignerActionList`2"\]


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/dayw51ee" target="_blank">System.ComponentModel.Design.DesignerActionList</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Vanara_Windows_Forms_Design_AttributedDesignerActionList">Vanara.Windows.Forms.Design.AttributedDesignerActionList</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Vanara.Windows.Forms.Design.TypedDesignerActionList(TComponentDesigner, TComponent)<br />
**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms_Design">Vanara.Windows.Forms.Design</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public abstract class TypedDesignerActionList<TComponentDesigner, TComponent> : AttributedDesignerActionList
where TComponentDesigner : ComponentDesigner
where TComponent : Component

```

**VB**<br />
``` VB
Public MustInherit Class TypedDesignerActionList(Of TComponentDesigner As ComponentDesigner, TComponent As Component)
	Inherits AttributedDesignerActionList
```


#### Type Parameters
&nbsp;<dl><dt>TComponentDesigner</dt><dd>\[Missing <typeparam name="TComponentDesigner"/> documentation for "T:Vanara.Windows.Forms.Design.TypedDesignerActionList`2"\]</dd><dt>TComponent</dt><dd>\[Missing <typeparam name="TComponent"/> documentation for "T:Vanara.Windows.Forms.Design.TypedDesignerActionList`2"\]</dd></dl>&nbsp;
The TypedDesignerActionList(TComponentDesigner, TComponent) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Vanara_Windows_Forms_Design_TypedDesignerActionList_2__ctor">TypedDesignerActionList(TComponentDesigner, TComponent)</a></td><td>
Initializes a new instance of the TypedDesignerActionList(TComponentDesigner, TComponent) class</td></tr></table>&nbsp;
<a href="#typeddesigneractionlist(*tcomponentdesigner*,-*tcomponent*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfzfdd43" target="_blank">AutoShow</a></td><td>
Gets or sets a value indicating whether the smart tag panel should automatically be displayed when it is created.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dayw51ee" target="_blank">DesignerActionList</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_Design_TypedDesignerActionList_2_Component">Component</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_Design_TypedDesignerActionList_2_ParentDesigner">ParentDesigner</a></td><td /></tr></table>&nbsp;
<a href="#typeddesigneractionlist(*tcomponentdesigner*,-*tcomponent*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Vanara_Windows_Forms_Design_AttributedDesignerActionList_GetComponentProperty__1">GetComponentProperty(T)</a></td><td> (Inherited from <a href="T_Vanara_Windows_Forms_Design_AttributedDesignerActionList">AttributedDesignerActionList</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms133586" target="_blank">GetService</a></td><td>
Returns an object that represents a service provided by the component associated with the <a href="http://msdn2.microsoft.com/en-us/library/dayw51ee" target="_blank">DesignerActionList</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dayw51ee" target="_blank">DesignerActionList</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Forms_Design_AttributedDesignerActionList_GetSortedActionItems">GetSortedActionItems</a></td><td> (Inherited from <a href="T_Vanara_Windows_Forms_Design_AttributedDesignerActionList">AttributedDesignerActionList</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Vanara_Windows_Forms_Design_AttributedDesignerActionList_SetComponentProperty__1">SetComponentProperty(T)</a></td><td> (Inherited from <a href="T_Vanara_Windows_Forms_Design_AttributedDesignerActionList">AttributedDesignerActionList</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#typeddesigneractionlist(*tcomponentdesigner*,-*tcomponent*)-class">Back to Top</a>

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
<a href="#typeddesigneractionlist(*tcomponentdesigner*,-*tcomponent*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Vanara_Windows_Forms_Design">Vanara.Windows.Forms.Design Namespace</a><br />