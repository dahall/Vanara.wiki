# ShellItem Class
 

Encapsulates an item in the Windows Shell.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Vanara.Windows.Shell.ShellItem<br />
**Namespace:**&nbsp;<a href="N_Vanara_Windows_Shell">Vanara.Windows.Shell</a><br />**Assembly:**&nbsp;Vanara.Windows.Shell (in Vanara.Windows.Shell.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public class ShellItem : IComparable<ShellItem>, 
	IDisposable, IEquatable<IShellItem>, IEquatable<ShellItem>
```

**VB**<br />
``` VB
Public Class ShellItem
	Implements IComparable(Of ShellItem), IDisposable, 
	IEquatable(Of IShellItem), IEquatable(Of ShellItem)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Windows.Shell/ShellItem.cs" title="View the source code">View Source</a><br />
The ShellItem type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellItem__ctor">ShellItem(String)</a></td><td>
Initializes a new instance of the ShellItem class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellItem__ctor_1">ShellItem(Uri)</a></td><td>
Initializes a new instance of the ShellItem class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellItem__ctor_2">ShellItem(KNOWNFOLDERID)</a></td><td>
Initializes a new instance of the ShellItem class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellItem__ctor_3">ShellItem(PIDL)</a></td><td>
Initializes a new instance of the ShellItem class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellItem__ctor_4">ShellItem(ShellItem, String)</a></td><td>
Initializes a new instance of the ShellItem class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellItem__ctor_5">ShellItem(ShellItem, PIDL)</a></td><td>
Initializes a new instance of the ShellItem class.</td></tr></table>&nbsp;
<a href="#shellitem-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellItem_Attributes">Attributes</a></td><td>
Gets the attributes for the Shell item.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Vanara_Windows_Shell_ShellItem_Desktop">Desktop</a></td><td>
Gets a reference to the primary Desktop.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellItem_DisplayName">DisplayName</a></td><td>
Gets the display name for the shell item.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellItem_ExecutableType">ExecutableType</a></td><td>
Gets the executable type of the file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellItem_FileSystemPath">FileSystemPath</a></td><td>
Gets the file system path if this item is part of the file system.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellItem_IconFilePath">IconFilePath</a></td><td>
Gets the name of the file that contains the icon representing this shell item with the resource ID appended.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellItem_IconOverlayIndex">IconOverlayIndex</a></td><td>
Gets the index of the icon overlay.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellItem_IncludeSlowProperties">IncludeSlowProperties</a></td><td>
Gets or sets a value indicating whether to include slow properties.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellItem_IsFileSystem">IsFileSystem</a></td><td>
Gets a value indicating whether this instance is part of the file system.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellItem_IsFolder">IsFolder</a></td><td>
Gets a value indicating whether this instance is folder.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellItem_IsLink">IsLink</a></td><td>
Gets a value indicating whether this instance is link.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellItem_Item">Item</a></td><td>
Gets the ShellItem with the specified child name.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellItem_LargeIcon">LargeIcon</a></td><td>
Gets the large icon for the file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellItem_Parent">Parent</a></td><td>
Gets the parent for the current item.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellItem_ParsingName">ParsingName</a></td><td>
Gets a string that can be used to parse an absolute value from the Desktop.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellItem_PIDL">PIDL</a></td><td>
Gets the item's ID list.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellItem_Properties">Properties</a></td><td>
Gets the property store for the item.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellItem_ReadWriteProperties">ReadWriteProperties</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellItem_SmallIcon">SmallIcon</a></td><td>
Gets the small icon for the file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellItem_SystemIcon">SystemIcon</a></td><td>
Gets the icon for this shell item from the system.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellItem_ToolTipText">ToolTipText</a></td><td>
Gets the normal tool tip text associated with this item.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Windows_Shell_ShellItem_TypeName">TypeName</a></td><td>
Gets the type name for the file.</td></tr></table>&nbsp;
<a href="#shellitem-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellItem_Dispose">Dispose</a></td><td>
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellItem_EnumerateChildren">EnumerateChildren</a></td><td>
Enumerates all children of this item. If this item is not a folder/container, this method will return an empty enumeration.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellItem_Equals">Equals(Object)</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, is equal to this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellItem_Equals_1">Equals(IShellItem)</a></td><td>
Indicates whether the current object is equal to another object of the same type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellItem_Equals_2">Equals(ShellItem)</a></td><td>
Indicates whether the current object is equal to another object of the same type.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Static member](media/static.gif "Static member")</td><td><a href="M_Vanara_Windows_Shell_ShellItem_GetClonedIcon">GetClonedIcon</a></td><td>
Gets an <a href="http://msdn2.microsoft.com/en-us/library/wkat843k" target="_blank">Icon</a> from an icon handle.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellItem_GetCLSID">GetCLSID</a></td><td>
Gets the CLSID of a supplied property key.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellItem_GetDisplayName">GetDisplayName</a></td><td>
Gets a formatted display name for this item.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellItem_GetHashCode">GetHashCode</a></td><td>
Returns a hash code for this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellItem_GetIcon">GetIcon</a></td><td>
Gets the icon defined by the set of flags provided.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellItem_GetIShellFolder">GetIShellFolder</a></td><td>
Gets the IShellFolder interface associated with this item.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellItem_GetProperty__1">GetProperty(T)</a></td><td>
Gets the property specified by *key*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellItem_GetToolTip">GetToolTip</a></td><td>
Gets the formatted tool tip text associated with this item.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Windows_Shell_ShellItem_ToString">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#shellitem-class">Back to Top</a>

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
<a href="#shellitem-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Vanara_Windows_Shell">Vanara.Windows.Shell Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">System.IComparable(T)</a><br /><a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">System.IDisposable</a><br /><a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">System.IEquatable(T)</a><br /><a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">System.IEquatable(T)</a><br />