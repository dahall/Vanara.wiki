# OverlappedAsync.EvaluateOverlappedFunction Method 
 

Cleans up and handles end of 'Begin' method and handles immediate return values.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static IAsyncResult EvaluateOverlappedFunction(
	OverlappedAsync.OverlappedAsyncResult asyncResult,
	bool functionResult
)
```

**VB**<br />
``` VB
Public Shared Function EvaluateOverlappedFunction ( 
	asyncResult As OverlappedAsync.OverlappedAsyncResult,
	functionResult As Boolean
) As IAsyncResult
```


#### Parameters
&nbsp;<dl><dt>asyncResult</dt><dd>Type: <a href="T_Vanara_PInvoke_OverlappedAsync_OverlappedAsyncResult">Vanara.PInvoke.OverlappedAsync.OverlappedAsyncResult</a><br />The asynchronous result.</dd><dt>functionResult</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if set to `true` sets the return value as Complete.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ft8a6455" target="_blank">IAsyncResult</a><br />A completed or errored <a href="http://msdn2.microsoft.com/en-us/library/ft8a6455" target="_blank">IAsyncResult</a> for the function

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/tac3tbxc" target="_blank">Win32Exception</a></td><td>Thrown when *functionResult* is false and the system is reporting a Win32 error.</td></tr></table>

## See Also


#### Reference
<a href="T_Vanara_PInvoke_OverlappedAsync">OverlappedAsync Class</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />