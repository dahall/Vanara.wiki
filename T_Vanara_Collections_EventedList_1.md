# EventedList(*T*) Class
 

A generic list that provides event for changes to the list. This is an alternative to ObservableCollection that provides distinct events for each action (add, insert, remove, changed).


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Vanara.Collections.EventedList(T)<br />
**Namespace:**&nbsp;<a href="N_Vanara_Collections">Vanara.Collections</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public class EventedList<T> : IList<T>, 
	ICollection<T>, IEnumerable<T>, IEnumerable, IList, ICollection
where T : INotifyPropertyChanged

```

**VB**<br />
``` VB
<SerializableAttribute>
Public Class EventedList(Of T As INotifyPropertyChanged)
	Implements IList(Of T), ICollection(Of T), 
	IEnumerable(Of T), IEnumerable, IList, ICollection
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/Collections/EventedList.cs" title="View the source code">View Source</a><br />

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of elements in the collection.</dd></dl>&nbsp;
The EventedList(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1__ctor">EventedList(T)()</a></td><td>
Initializes a new instance of the EventedList(T) class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1__ctor_1">EventedList(T)(IEnumerable(T))</a></td><td>
Initializes a new instance of the EventedList(T) class that contains elements copied from the specified collection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1__ctor_2">EventedList(T)(Int32)</a></td><td>
Initializes a new instance of the EventedList(T) class providing an initial capacity.</td></tr></table>&nbsp;
<a href="#eventedlist(*t*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Collections_EventedList_1_Capacity">Capacity</a></td><td>
Gets or sets the capacity.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Collections_EventedList_1_Count">Count</a></td><td>
Gets the number of elements contained in the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Collections_EventedList_1_Item">Item</a></td><td>
Gets or sets the element at the specified index.</td></tr></table>&nbsp;
<a href="#eventedlist(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_Add">Add</a></td><td>
Adds an item to the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_AddRange">AddRange(IEnumerable(T))</a></td><td>
Adds the range of items to the list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_AddRange_1">AddRange(T[])</a></td><td>
Adds the range of items to the list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_AsReadOnly">AsReadOnly</a></td><td>
Determines if the collection is read-only.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_BinarySearch_1">BinarySearch(T)</a></td><td>
Searches the entire sorted EventedList(T) for an element using the default comparer and returns the zero-based index of the element.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_BinarySearch_2">BinarySearch(T, IComparer(T))</a></td><td>
Searches the entire sorted EventedList(T) for an element using the specified comparer and returns the zero-based index of the element.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_BinarySearch">BinarySearch(Int32, Int32, T, IComparer(T))</a></td><td>
Searches a range of elements in the sorted EventedList(T) for an element using the specified comparer and returns the zero-based index of the element.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_Clear">Clear</a></td><td>
Removes all items from the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_Contains">Contains</a></td><td>
Determines whether the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a> contains a specific value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_ConvertAll__1">ConvertAll(TOutput)</a></td><td>
Converts all.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_CopyTo_1">CopyTo(T[], Int32)</a></td><td>
Copies the elements of the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a> to an <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a>, starting at a particular <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_CopyTo">CopyTo(Int32, T[], Int32, Int32)</a></td><td>
Copies to.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_Exists">Exists</a></td><td>
Determines if an item matches the specified predicate.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_Find">Find</a></td><td>
Finds the specified match.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_FindAll">FindAll</a></td><td>
Finds all.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_FindIndex_2">FindIndex(Predicate(T))</a></td><td>
Finds the index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_FindIndex_1">FindIndex(Int32, Predicate(T))</a></td><td>
Finds the index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_FindIndex">FindIndex(Int32, Int32, Predicate(T))</a></td><td>
Finds the index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_FindLast">FindLast</a></td><td>
Finds the last.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_FindLastIndex_2">FindLastIndex(Predicate(T))</a></td><td>
Finds the last index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_FindLastIndex_1">FindLastIndex(Int32, Predicate(T))</a></td><td>
Finds the last index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_FindLastIndex">FindLastIndex(Int32, Int32, Predicate(T))</a></td><td>
Finds the last index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_ForEach">ForEach</a></td><td>
Performs an action on each item in the collection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_GetEnumerator">GetEnumerator</a></td><td>
Returns an enumerator that iterates through the collection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_GetRange">GetRange</a></td><td>
Gets the range of items and returns then in another list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_IndexOf">IndexOf(T)</a></td><td>
Determines the index of a specific item in the <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList(T)</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_IndexOf_1">IndexOf(T, Int32)</a></td><td>
Indexes the of.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_IndexOf_2">IndexOf(T, Int32, Int32)</a></td><td>
Indexes the of.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_Insert">Insert</a></td><td>
Inserts an item to the <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList(T)</a> at the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_InsertRange">InsertRange</a></td><td>
Inserts the range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_LastIndexOf">LastIndexOf(T)</a></td><td>
Lasts the index of.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_LastIndexOf_1">LastIndexOf(T, Int32)</a></td><td>
Lasts the index of.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_LastIndexOf_2">LastIndexOf(T, Int32, Int32)</a></td><td>
Lasts the index of.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Vanara_Collections_EventedList_1_OnItemAdded">OnItemAdded</a></td><td>
Called when [insert].</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Vanara_Collections_EventedList_1_OnItemChanged">OnItemChanged</a></td><td>
Called when [set].</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Vanara_Collections_EventedList_1_OnItemDeleted">OnItemDeleted</a></td><td>
Called when [remove].</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Vanara_Collections_EventedList_1_OnItemPropertyChanged">OnItemPropertyChanged</a></td><td>
Called when [item property changed].</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Vanara_Collections_EventedList_1_OnReset">OnReset</a></td><td>
Called when [clear].</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_Remove">Remove</a></td><td>
Removes the first occurrence of a specific object from the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_RemoveAll">RemoveAll</a></td><td>
Removes all.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_RemoveAt">RemoveAt</a></td><td>
Removes the <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList(T)</a> item at the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_RemoveRange">RemoveRange</a></td><td>
Removes the range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_Reverse">Reverse()</a></td><td>
Reverses this instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_Reverse_1">Reverse(Int32, Int32)</a></td><td>
Reverses the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_Sort">Sort()</a></td><td>
Sorts this instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_Sort_1">Sort(IComparer(T))</a></td><td>
Sorts the specified comparer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_Sort_2">Sort(Int32, Int32, IComparer(T))</a></td><td>
Sorts the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_ToArray">ToArray</a></td><td>
Toes the array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_TrimExcess">TrimExcess</a></td><td>
Trims the excess.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Vanara_Collections_EventedList_1_TrueForAll">TrueForAll</a></td><td>
Trues for all.</td></tr></table>&nbsp;
<a href="#eventedlist(*t*)-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Vanara_Collections_EventedList_1_ItemAdded">ItemAdded</a></td><td>
Occurs when an item has been added.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Vanara_Collections_EventedList_1_ItemChanged">ItemChanged</a></td><td>
Occurs when an item has changed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Vanara_Collections_EventedList_1_ItemDeleted">ItemDeleted</a></td><td>
Occurs when an item has been deleted.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Vanara_Collections_EventedList_1_ItemPropertyChanged">ItemPropertyChanged</a></td><td>
Occurs when an item's property value has been changed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Vanara_Collections_EventedList_1_Reset">Reset</a></td><td>
Occurs when the list has been reset.</td></tr></table>&nbsp;
<a href="#eventedlist(*t*)-class">Back to Top</a>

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
 (Defined by <a href="T_Vanara_Extensions_ReflectionExtensions">ReflectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_InteropExtensions_MarshalToPtr__1_1">MarshalToPtr(T)(IntPtr, Int32)</a></td><td>Overloaded.  
Marshals data from a managed list of specified type to a pre-allocated unmanaged block of memory.
 (Defined by <a href="T_Vanara_Extensions_InteropExtensions">InteropExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_InteropExtensions_MarshalToPtr__1">MarshalToPtr(T)(Func(Int32, IntPtr), Int32, Int32)</a></td><td>Overloaded.  
Marshals data from a managed list of specified type to an unmanaged block of memory allocated by the *memAlloc* method.
 (Defined by <a href="T_Vanara_Extensions_InteropExtensions">InteropExtensions</a>.)</td></tr></table>&nbsp;
<a href="#eventedlist(*t*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Vanara_Collections">Vanara.Collections Namespace</a><br />