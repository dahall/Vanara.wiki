# NetworkListManager.IEnumerableList(*T*, *TLookup*) Interface
 

\[Missing <summary> documentation for "T:Vanara.Network.NetworkListManager.IEnumerableList`2"\]

**Namespace:**&nbsp;<a href="N_Vanara_Network">Vanara.Network</a><br />**Assembly:**&nbsp;Vanara.SystemServices (in Vanara.SystemServices.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public interface IEnumerableList<T, in TLookup> : IEnumerable<T>, 
	IEnumerable

```

**VB**<br />
``` VB
Public Interface IEnumerableList(Of T, In TLookup)
	Inherits IEnumerable(Of T), IEnumerable
```

<a href="https://github.com/dahall/Vanara/blob/master/src/System/Network/NetworkListManager.cs" title="View the source code">View Source</a><br />

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "T:Vanara.Network.NetworkListManager.IEnumerableList`2"\]</dd><dt>TLookup</dt><dd>\[Missing <typeparam name="TLookup"/> documentation for "T:Vanara.Network.NetworkListManager.IEnumerableList`2"\]</dd></dl>&nbsp;
The NetworkListManager.IEnumerableList(T, TLookup) type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Network_NetworkListManager_IEnumerableList_2_Item">Item</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Vanara_Network_NetworkListManager_IEnumerableList_2_Length">Length</a></td><td /></tr></table>&nbsp;
<a href="#networklistmanager.ienumerablelist(*t*,-*tlookup*)-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/s793z9y2" target="_blank">GetEnumerator</a></td><td>
Returns an enumerator that iterates through the collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*).)</td></tr></table>&nbsp;
<a href="#networklistmanager.ienumerablelist(*t*,-*tlookup*)-interface">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_InteropExtensions_MarshalToPtr__1_1">MarshalToPtr(T)(IntPtr, Int32)</a></td><td>Overloaded.  
Marshals data from a managed list of specified type to a pre-allocated unmanaged block of memory.
 (Defined by <a href="T_Vanara_Extensions_InteropExtensions">InteropExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Vanara_Extensions_InteropExtensions_MarshalToPtr__1">MarshalToPtr(T)(Func(Int32, IntPtr), Int32, Int32)</a></td><td>Overloaded.  
Marshals data from a managed list of specified type to an unmanaged block of memory allocated by the *memAlloc* method.
 (Defined by <a href="T_Vanara_Extensions_InteropExtensions">InteropExtensions</a>.)</td></tr></table>&nbsp;
<a href="#networklistmanager.ienumerablelist(*t*,-*tlookup*)-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_Vanara_Network">Vanara.Network Namespace</a><br />