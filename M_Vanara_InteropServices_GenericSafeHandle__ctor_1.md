# GenericSafeHandle Constructor (Func(IntPtr, Boolean))
 

Initializes a new instance of the <a href="T_Vanara_InteropServices_GenericSafeHandle">GenericSafeHandle</a> class.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public GenericSafeHandle(
	Func<IntPtr, bool> closeMethod
)
```

**VB**<br />
``` VB
Public Sub New ( 
	closeMethod As Func(Of IntPtr, Boolean)
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/GenericSafeHandle.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>closeMethod</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)<br />The delegate method for closing the handle.</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_InteropServices_GenericSafeHandle">GenericSafeHandle Class</a><br /><a href="Overload_Vanara_InteropServices_GenericSafeHandle__ctor">GenericSafeHandle Overload</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />