# Win32Error.ThrowIfFailed Method (Win32Error, String)
 

Throws if failed.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static void ThrowIfFailed(
	Win32Error err,
	string message = null
)
```

**VB**<br />
``` VB
Public Shared Sub ThrowIfFailed ( 
	err As Win32Error,
	Optional message As String = Nothing
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinError/Win32Error.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>err</dt><dd>Type: <a href="T_Vanara_PInvoke_Win32Error">Vanara.PInvoke.Win32Error</a><br />The error.</dd><dt>message (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The message.</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_PInvoke_Win32Error">Win32Error Structure</a><br /><a href="Overload_Vanara_PInvoke_Win32Error_ThrowIfFailed">ThrowIfFailed Overload</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />