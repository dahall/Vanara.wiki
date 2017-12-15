# OverlappedAsync.SetupOverlappedFunction Method 
 

Setups the class that holds the overlapped call details. Use at the start of the 'Begin' method.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static OverlappedAsync.OverlappedAsyncResult SetupOverlappedFunction(
	SafeFileHandle hDevice,
	AsyncCallback userCallback,
	Object userState
)
```

**VB**<br />
``` VB
Public Shared Function SetupOverlappedFunction ( 
	hDevice As SafeFileHandle,
	userCallback As AsyncCallback,
	userState As Object
) As OverlappedAsync.OverlappedAsyncResult
```


#### Parameters
&nbsp;<dl><dt>hDevice</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/3y85x3e7" target="_blank">Microsoft.Win32.SafeHandles.SafeFileHandle</a><br />The handle to bind to.</dd><dt>userCallback</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ckbe7yh5" target="_blank">System.AsyncCallback</a><br />The user callback method.</dd><dt>userState</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />A variable that is passed to all receiving methods in the asynchronous methods. Can be use to hold any user defined object.</dd></dl>

#### Return Value
Type: <a href="T_Vanara_PInvoke_OverlappedAsync_OverlappedAsyncResult">OverlappedAsync.OverlappedAsyncResult</a><br />An <a href="T_Vanara_PInvoke_OverlappedAsync_OverlappedAsyncResult">OverlappedAsync.OverlappedAsyncResult</a> instance for the asynchronous calls.

## See Also


#### Reference
<a href="T_Vanara_PInvoke_OverlappedAsync">OverlappedAsync Class</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />