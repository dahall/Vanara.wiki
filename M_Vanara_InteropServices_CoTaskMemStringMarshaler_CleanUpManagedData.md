# CoTaskMemStringMarshaler.CleanUpManagedData Method 
 

Performs necessary cleanup of the managed data when it is no longer needed.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public void CleanUpManagedData(
	Object ManagedObj
)
```

**VB**<br />
``` VB
Public Sub CleanUpManagedData ( 
	ManagedObj As Object
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/InteropServices/CoTaskMemStringMarshaler.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>ManagedObj</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The managed object to be destroyed.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/bzhw4216" target="_blank">ICustomMarshaler.CleanUpManagedData(Object)</a><br />

## See Also


#### Reference
<a href="T_Vanara_InteropServices_CoTaskMemStringMarshaler">CoTaskMemStringMarshaler Class</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />