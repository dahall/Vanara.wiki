# AttributedComponentDesignerEx(*TComponent*) Class
 

\[Missing <summary> documentation for "T:Vanara.Windows.Forms.Design.AttributedComponentDesignerEx`1"\]


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/72ea7ss5" target="_blank">System.ComponentModel.Design.ComponentDesigner</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Vanara_Windows_Forms_Design_AttributedComponentDesigner_1">Vanara.Windows.Forms.Design.AttributedComponentDesigner</a>(*TComponent*)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Vanara.Windows.Forms.Design.AttributedComponentDesignerEx(TComponent)<br />
**Namespace:**&nbsp;<a href="N_Vanara_Windows_Forms_Design">Vanara.Windows.Forms.Design</a><br />**Assembly:**&nbsp;Vanara.Windows.Forms (in Vanara.Windows.Forms.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public abstract class AttributedComponentDesignerEx<TComponent> : AttributedComponentDesigner<TComponent>
where TComponent : Component

```

**VB**<br />
``` VB
Public MustInherit Class AttributedComponentDesignerEx(Of TComponent As Component)
	Inherits AttributedComponentDesigner(Of TComponent)
```


#### Type Parameters
&nbsp;<dl><dt>TComponent</dt><dd>\[Missing <typeparam name="TComponent"/> documentation for "T:Vanara.Windows.Forms.Design.AttributedComponentDesignerEx`1"\]</dd></dl>&nbsp;
The AttributedComponentDesignerEx(TComponent) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Vanara_Windows_Forms_Design_AttributedComponentDesignerEx_1__ctor">AttributedComponentDesignerEx(TComponent)</a></td><td>
Initializes a new instance of the AttributedComponentDesignerEx(TComponent) class</td></tr></table>&nbsp;
<a href="#attributedcomponentdesignerex(*tcomponent*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_Design_AttributedComponentDesigner_1_ActionLists">ActionLists</a></td><td> (Inherited from <a href="T_Vanara_Windows_Forms_Design_AttributedComponentDesigner_1">AttributedComponentDesigner(TComponent)</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_Vanara_Windows_Forms_Design_AttributedComponentDesigner_1_Actions">Actions</a></td><td> (Inherited from <a href="T_Vanara_Windows_Forms_Design_AttributedComponentDesigner_1">AttributedComponentDesigner(TComponent)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/fs87wbxy" target="_blank">AssociatedComponents</a></td><td>
Gets the collection of components associated with the component managed by the designer.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/72ea7ss5" target="_blank">ComponentDesigner</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_Design_AttributedComponentDesignerEx_1_BehaviorService">BehaviorService</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_Design_AttributedComponentDesigner_1_Component">Component</a></td><td> (Inherited from <a href="T_Vanara_Windows_Forms_Design_AttributedComponentDesigner_1">AttributedComponentDesigner(TComponent)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_Design_AttributedComponentDesignerEx_1_ComponentChangeService">ComponentChangeService</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_Design_AttributedComponentDesignerEx_1_Glyphs">Glyphs</a></td><td /></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c97hx7xc" target="_blank">InheritanceAttribute</a></td><td>
Gets an attribute that indicates the type of inheritance of the associated component.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/72ea7ss5" target="_blank">ComponentDesigner</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c9b88ey0" target="_blank">Inherited</a></td><td>
Gets a value indicating whether this component is inherited.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/72ea7ss5" target="_blank">ComponentDesigner</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/9126b1k7" target="_blank">ParentComponent</a></td><td>
Gets the parent component for this designer.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/72ea7ss5" target="_blank">ComponentDesigner</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_Vanara_Windows_Forms_Design_AttributedComponentDesigner_1_PropertiesToRemove">PropertiesToRemove</a></td><td> (Inherited from <a href="T_Vanara_Windows_Forms_Design_AttributedComponentDesigner_1">AttributedComponentDesigner(TComponent)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_Design_AttributedComponentDesignerEx_1_SelectionService">SelectionService</a></td><td /></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c8b45syx" target="_blank">ShadowProperties</a></td><td>
Gets a collection of property values that override user settings.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/72ea7ss5" target="_blank">ComponentDesigner</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Forms_Design_AttributedComponentDesigner_1_Verbs">Verbs</a></td><td> (Inherited from <a href="T_Vanara_Windows_Forms_Design_AttributedComponentDesigner_1">AttributedComponentDesigner(TComponent)</a>.)</td></tr></table>&nbsp;
<a href="#attributedcomponentdesignerex(*tcomponent*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/s5ssshh7" target="_blank">Dispose()</a></td><td>
Releases all resources used by the <a href="http://msdn2.microsoft.com/en-us/library/72ea7ss5" target="_blank">ComponentDesigner</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/72ea7ss5" target="_blank">ComponentDesigner</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Vanara_Windows_Forms_Design_AttributedComponentDesignerEx_1_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the AttributedComponentDesignerEx(TComponent) and optionally releases the managed resources
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/ezce6x9k" target="_blank">ComponentDesigner.Dispose(Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ba9af7tx" target="_blank">DoDefaultAction</a></td><td>
Creates a method signature in the source code file for the default event on the component and navigates the user's cursor to that location.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/72ea7ss5" target="_blank">ComponentDesigner</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wad9h9z7" target="_blank">Finalize</a></td><td>
Attempts to free resources by calling Dispose(false) before the object is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/72ea7ss5" target="_blank">ComponentDesigner</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/txzwfxb4" target="_blank">GetService(Type)</a></td><td>
Attempts to retrieve the specified type of service from the design mode site of the designer's component.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/72ea7ss5" target="_blank">ComponentDesigner</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Vanara_Windows_Forms_Design_AttributedComponentDesignerEx_1_GetService__1">GetService(TS)()</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Forms_Design_AttributedComponentDesignerEx_1_Initialize">Initialize</a></td><td> (Overrides <a href="http://msdn2.microsoft.com/en-us/library/d34y2e3b" target="_blank">ComponentDesigner.Initialize(IComponent)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bs5h878c" target="_blank">InitializeExistingComponent</a></td><td>
Reinitializes an existing component.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/72ea7ss5" target="_blank">ComponentDesigner</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/s6675238" target="_blank">InitializeNewComponent</a></td><td>
Initializes a newly created component.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/72ea7ss5" target="_blank">ComponentDesigner</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/d3ysw4z3" target="_blank">InitializeNonDefault</a></td><td> **Obsolete. **
Initializes the settings for an imported component that is already initialized to settings other than the defaults.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/72ea7ss5" target="_blank">ComponentDesigner</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/z5y86zbx" target="_blank">InvokeGetInheritanceAttribute</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/2xwdxtes" target="_blank">InheritanceAttribute</a> of the specified <a href="http://msdn2.microsoft.com/en-us/library/72ea7ss5" target="_blank">ComponentDesigner</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/72ea7ss5" target="_blank">ComponentDesigner</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Vanara_Windows_Forms_Design_AttributedComponentDesignerEx_1_OnComponentChanged">OnComponentChanged</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Vanara_Windows_Forms_Design_AttributedComponentDesignerEx_1_OnSelectionChanged">OnSelectionChanged</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/1ytazsb2" target="_blank">OnSetComponentDefaults</a></td><td> **Obsolete. **
Sets the default properties for the component.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/72ea7ss5" target="_blank">ComponentDesigner</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/z0d6et85" target="_blank">PostFilterAttributes</a></td><td>
Allows a designer to change or remove items from the set of attributes that it exposes through a <a href="http://msdn2.microsoft.com/en-us/library/7z7xccyw" target="_blank">TypeDescriptor</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/72ea7ss5" target="_blank">ComponentDesigner</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c9668hd7" target="_blank">PostFilterEvents</a></td><td>
Allows a designer to change or remove items from the set of events that it exposes through a <a href="http://msdn2.microsoft.com/en-us/library/7z7xccyw" target="_blank">TypeDescriptor</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/72ea7ss5" target="_blank">ComponentDesigner</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/t5yksf5k" target="_blank">PostFilterProperties</a></td><td>
Allows a designer to change or remove items from the set of properties that it exposes through a <a href="http://msdn2.microsoft.com/en-us/library/7z7xccyw" target="_blank">TypeDescriptor</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/72ea7ss5" target="_blank">ComponentDesigner</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/72a9btsc" target="_blank">PreFilterAttributes</a></td><td>
Allows a designer to add to the set of attributes that it exposes through a <a href="http://msdn2.microsoft.com/en-us/library/7z7xccyw" target="_blank">TypeDescriptor</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/72ea7ss5" target="_blank">ComponentDesigner</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dz79kfsd" target="_blank">PreFilterEvents</a></td><td>
Allows a designer to add to the set of events that it exposes through a <a href="http://msdn2.microsoft.com/en-us/library/7z7xccyw" target="_blank">TypeDescriptor</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/72ea7ss5" target="_blank">ComponentDesigner</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Vanara_Windows_Forms_Design_AttributedComponentDesigner_1_PreFilterProperties">PreFilterProperties</a></td><td> (Inherited from <a href="T_Vanara_Windows_Forms_Design_AttributedComponentDesigner_1">AttributedComponentDesigner(TComponent)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/72sy5h7z" target="_blank">RaiseComponentChanged</a></td><td>
Notifies the <a href="http://msdn2.microsoft.com/en-us/library/22dytfsd" target="_blank">IComponentChangeService</a> that this component has been changed.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/72ea7ss5" target="_blank">ComponentDesigner</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/a1kfh2dh" target="_blank">RaiseComponentChanging</a></td><td>
Notifies the <a href="http://msdn2.microsoft.com/en-us/library/22dytfsd" target="_blank">IComponentChangeService</a> that this component is about to be changed.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/72ea7ss5" target="_blank">ComponentDesigner</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#attributedcomponentdesignerex(*tcomponent*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Windows_Forms_Design_ComponentDesignerExtension_EditValue">EditValue</a></td><td>
Launches the design-time editor for the property of the component behind a designer.
 (Defined by <a href="T_Vanara_Windows_Forms_Design_ComponentDesignerExtension">ComponentDesignerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_GetPropertyValue__1">GetPropertyValue(T)</a></td><td>
Gets a named property value from an object.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_InvokeMethod">InvokeMethod(String, Object[])</a></td><td>Overloaded.  
Invokes a named method on an object with parameters and no return value.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_InvokeMethod_1">InvokeMethod(String, Type[], Object[])</a></td><td>Overloaded.  
Invokes a named method on an object with parameters and no return value.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_InvokeMethod__1">InvokeMethod(T)(String, Object[])</a></td><td>Overloaded.  
Invokes a named method on an object with parameters and no return value.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_ReflectionExtensions_InvokeMethod__1_1">InvokeMethod(T)(String, Type[], Object[])</a></td><td>Overloaded.  
Invokes a named method on an object with parameters and no return value.
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Windows_Forms_Design_ComponentDesignerExtension_SetComponentProperty__1">SetComponentProperty(T)</a></td><td>
Sets a property on the component behind a designer.
 (Defined by <a href="T_Vanara_Windows_Forms_Design_ComponentDesignerExtension">ComponentDesignerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Windows_Forms_Design_ComponentDesignerExtension_ShowDialog">ShowDialog</a></td><td>
Shows a form tied to a designer.
 (Defined by <a href="T_Vanara_Windows_Forms_Design_ComponentDesignerExtension">ComponentDesignerExtension</a>.)</td></tr></table>&nbsp;
<a href="#attributedcomponentdesignerex(*tcomponent*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Vanara_Windows_Forms_Design">Vanara.Windows.Forms.Design Namespace</a><br />