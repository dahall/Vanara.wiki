# CoTaskMemStringMarshaler.MarshalNativeToManaged Method 
 

Converts the unmanaged data to managed data.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public Object MarshalNativeToManaged(
	IntPtr pNativeData
)
```

**VB**<br />
``` VB
Public Function MarshalNativeToManaged ( 
	pNativeData As IntPtr
) As Object
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/InteropServices/CoTaskMemStringMarshaler.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>pNativeData</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />A pointer to the unmanaged data to be wrapped.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br />Returns the managed view of the COM data.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/zdshsf1d" target="_blank">ICustomMarshaler.MarshalNativeToManaged(IntPtr)</a><br />

## See Also


#### Reference
<a href="T_Vanara_InteropServices_CoTaskMemStringMarshaler">CoTaskMemStringMarshaler Class</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />