# CoTaskMemStringMarshaler.CleanUpNativeData Method 
 

Performs necessary cleanup of the unmanaged data when it is no longer needed.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public void CleanUpNativeData(
	IntPtr pNativeData
)
```

**VB**<br />
``` VB
Public Sub CleanUpNativeData ( 
	pNativeData As IntPtr
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/InteropServices/CoTaskMemStringMarshaler.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>pNativeData</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />A pointer to the unmanaged data to be destroyed.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/xs676ys4" target="_blank">ICustomMarshaler.CleanUpNativeData(IntPtr)</a><br />

## See Also


#### Reference
<a href="T_Vanara_InteropServices_CoTaskMemStringMarshaler">CoTaskMemStringMarshaler Class</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />