# OverlappedAsync.EndOverlappedFunction Method 
 

Cleans up at the end of the <a href="http://msdn2.microsoft.com/en-us/library/a059s071" target="_blank">Pack(IOCompletionCallback, Object)</a> callback method.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static Object EndOverlappedFunction(
	IAsyncResult asyncResult
)
```

**VB**<br />
``` VB
Public Shared Function EndOverlappedFunction ( 
	asyncResult As IAsyncResult
) As Object
```


#### Parameters
&nbsp;<dl><dt>asyncResult</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ft8a6455" target="_blank">System.IAsyncResult</a><br />The asynchronous result.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br />The object passed into the <a href="http://msdn2.microsoft.com/en-us/library/a059s071" target="_blank">Pack(IOCompletionCallback, Object)</a> method.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>asyncResult</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>Argument must be of type AsyncResult - asyncResult</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>Asynchronous end method called twice.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/tac3tbxc" target="_blank">Win32Exception</a></td><td>Another Win32 error.</td></tr></table>

## See Also


#### Reference
<a href="T_Vanara_PInvoke_OverlappedAsync">OverlappedAsync Class</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />