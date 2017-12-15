# NTStatus.ThrowIfFailed Method (UInt32, String)
 

If the supplied raw NTStatus value represents a failure, throw the associated <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> with the optionally supplied message.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static void ThrowIfFailed(
	uint ntstatus,
	string message = null
)
```

**VB**<br />
``` VB
Public Shared Sub ThrowIfFailed ( 
	ntstatus As UInteger,
	Optional message As String = Nothing
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinError/NTStatus.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>ntstatus</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The 32-bit raw NTStatus value.</dd><dt>message (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The optional message to assign to the <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_PInvoke_NTStatus">NTStatus Structure</a><br /><a href="Overload_Vanara_PInvoke_NTStatus_ThrowIfFailed">ThrowIfFailed Overload</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />