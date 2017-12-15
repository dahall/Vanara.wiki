# GenericSafeHandle Constructor (IntPtr, Func(IntPtr, Boolean), Boolean)
 

Initializes a new instance of the <a href="T_Vanara_InteropServices_GenericSafeHandle">GenericSafeHandle</a> class.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public GenericSafeHandle(
	IntPtr ptr,
	Func<IntPtr, bool> closeMethod,
	bool ownsHandle = true
)
```

**VB**<br />
``` VB
Public Sub New ( 
	ptr As IntPtr,
	closeMethod As Func(Of IntPtr, Boolean),
	Optional ownsHandle As Boolean = true
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/GenericSafeHandle.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>ptr</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />The PTR.</dd><dt>closeMethod</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)<br />The delegate method for closing the handle.</dd><dt>ownsHandle (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if set to `true` [owns handle].</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>closeMethod</td></tr></table>

## See Also


#### Reference
<a href="T_Vanara_InteropServices_GenericSafeHandle">GenericSafeHandle Class</a><br /><a href="Overload_Vanara_InteropServices_GenericSafeHandle__ctor">GenericSafeHandle Overload</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />