# SafeMemoryHandleExt(*TMem*).ToArray(*T*) Method 
 

Extracts an array of structures of *T* containing *count* items.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>This call can cause memory exceptions if the pointer does not have sufficient allocated memory to retrieve all the structures.</td></tr></table>&nbsp;
**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public T[] ToArray<T>(
	int count,
	int prefixBytes = 0
)

```

**VB**<br />
``` VB
Public Function ToArray(Of T) ( 
	count As Integer,
	Optional prefixBytes As Integer = 0
) As T()
```


#### Parameters
&nbsp;<dl><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of structures to retrieve.</dd><dt>prefixBytes (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of bytes to skip before reading the structures.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the structures to retrieve.</dd></dl>

#### Return Value
Type: *T*[]<br />An array of structures of *T*.

#### Implements
<a href="M_Vanara_InteropServices_ISafeMemoryHandle_ToArray__1">ISafeMemoryHandle.ToArray(T)(Int32, Int32)</a><br />

## See Also


#### Reference
<a href="T_Vanara_InteropServices_SafeMemoryHandleExt_1">SafeMemoryHandleExt(TMem) Class</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />