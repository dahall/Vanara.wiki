# SafeCoTaskMemHandle.CreateFromStructure(*T*) Method 
 

Allocates from unmanaged memory sufficient memory to hold an object of type T.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static SafeCoTaskMemHandle CreateFromStructure<T>(
	T value = null
)

```

**VB**<br />
``` VB
Public Shared Function CreateFromStructure(Of T) ( 
	Optional value As T = Nothing
) As SafeCoTaskMemHandle
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/SafeCoTaskMemHandle.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>value (Optional)</dt><dd>Type: *T*<br />The value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Native type</dd></dl>

#### Return Value
Type: <a href="T_Vanara_InteropServices_SafeCoTaskMemHandle">SafeCoTaskMemHandle</a><br /><a href="T_Vanara_InteropServices_SafeCoTaskMemHandle">SafeCoTaskMemHandle</a> object to an native (unmanaged) memory block the size of T.

## See Also


#### Reference
<a href="T_Vanara_InteropServices_SafeCoTaskMemHandle">SafeCoTaskMemHandle Class</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />