# SafeMemoryHandleExt(*TMem*).ToStructure(*T*) Method 
 

Marshals data from this block of memory to a newly allocated managed object of the type specified by a generic type parameter.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public T ToStructure<T>()

```

**VB**<br />
``` VB
Public Function ToStructure(Of T) As T
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the object to which the data is to be copied. This must be a structure.</dd></dl>

#### Return Value
Type: *T*<br />A managed object that contains the data that this <a href="T_Vanara_InteropServices_SafeMemoryHandleExt_1">SafeMemoryHandleExt(TMem)</a> holds.

#### Implements
<a href="M_Vanara_InteropServices_ISafeMemoryHandle_ToStructure__1">ISafeMemoryHandle.ToStructure(T)()</a><br />

## See Also


#### Reference
<a href="T_Vanara_InteropServices_SafeMemoryHandleExt_1">SafeMemoryHandleExt(TMem) Class</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />