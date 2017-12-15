# HRESULT.ThrowIfFailed Method (Int32, String)
 

If the supplied raw HRESULT value represents a failure, throw the associated <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> with the optionally supplied message.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static void ThrowIfFailed(
	int hresult,
	string message = null
)
```

**VB**<br />
``` VB
Public Shared Sub ThrowIfFailed ( 
	hresult As Integer,
	Optional message As String = Nothing
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinError/HRESULT.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>hresult</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The 32-bit raw HRESULT value.</dd><dt>message (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The optional message to assign to the <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_PInvoke_HRESULT">HRESULT Structure</a><br /><a href="Overload_Vanara_PInvoke_HRESULT_ThrowIfFailed">ThrowIfFailed Overload</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />