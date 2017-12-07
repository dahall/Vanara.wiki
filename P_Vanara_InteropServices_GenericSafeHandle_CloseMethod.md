# GenericSafeHandle.CloseMethod Property 
 

Gets or sets the close method.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
protected virtual Func<IntPtr, bool> CloseMethod { get; }
```

**VB**<br />
``` VB
Protected Overridable ReadOnly Property CloseMethod As Func(Of IntPtr, Boolean)
	Get
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/GenericSafeHandle.cs" title="View the source code">View Source</a><br />

#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)<br />The close method.

## See Also


#### Reference
<a href="T_Vanara_InteropServices_GenericSafeHandle">GenericSafeHandle Class</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />