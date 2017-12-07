# SafeMemoryHandleExt(*TMem*).AddSubReference Method 
 

Adds reference to other SafeMemoryHandle objects, the pointer to which are referred to by this object. This is to ensure that such objects being referred to wouldn't be unreferenced until this object is active. For e.g. when this object is an array of pointers to other objects

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public void AddSubReference(
	IEnumerable<ISafeMemoryHandle> children
)
```

**VB**<br />
``` VB
Public Sub AddSubReference ( 
	children As IEnumerable(Of ISafeMemoryHandle)
)
```


#### Parameters
&nbsp;<dl><dt>children</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Vanara_InteropServices_ISafeMemoryHandle">ISafeMemoryHandle</a>)<br />Collection of SafeMemoryHandle objects referred to by this object.</dd></dl>

#### Implements
<a href="M_Vanara_InteropServices_ISafeMemoryHandle_AddSubReference">ISafeMemoryHandle.AddSubReference(IEnumerable(ISafeMemoryHandle))</a><br />

## See Also


#### Reference
<a href="T_Vanara_InteropServices_SafeMemoryHandleExt_1">SafeMemoryHandleExt(TMem) Class</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />