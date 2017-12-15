# CoTaskMemStringMarshaler.MarshalManagedToNative Method 
 

Converts the managed data to unmanaged data.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public IntPtr MarshalManagedToNative(
	Object ManagedObj
)
```

**VB**<br />
``` VB
Public Function MarshalManagedToNative ( 
	ManagedObj As Object
) As IntPtr
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/InteropServices/CoTaskMemStringMarshaler.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>ManagedObj</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The managed object to be converted.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a><br />Returns the COM view of the managed object.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/w5ewy03w" target="_blank">ICustomMarshaler.MarshalManagedToNative(Object)</a><br />

## See Also


#### Reference
<a href="T_Vanara_InteropServices_CoTaskMemStringMarshaler">CoTaskMemStringMarshaler Class</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />