# SafeCoTaskMemString.CharCapacity Property 
 

Gets the number of allocated characters or -1 if the size is unknown (for example if it is holding a <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a>.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public int CharCapacity { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property CharCapacity As Integer
	Get
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/SafeCoTaskMemString.cs" title="View the source code">View Source</a><br />

#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The number of characters bytes.

## See Also


#### Reference
<a href="T_Vanara_InteropServices_SafeCoTaskMemString">SafeCoTaskMemString Class</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />