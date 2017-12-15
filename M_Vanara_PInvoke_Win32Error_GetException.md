# Win32Error.GetException Method 
 

Gets the .NET <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> associated with the HRESULT value and optionally adds the supplied message.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public Exception GetException(
	string message = null
)
```

**VB**<br />
``` VB
Public Function GetException ( 
	Optional message As String = Nothing
) As Exception
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinError/Win32Error.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>message (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The optional message to assign to the <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a><br />The associated <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> or `null` if this HRESULT is not a failure.

## See Also


#### Reference
<a href="T_Vanara_PInvoke_Win32Error">Win32Error Structure</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />