# Win32Error&nbsp;Explicit Conversion (Win32Error to HRESULT)
 

Performs an explicit conversion from <a href="T_Vanara_PInvoke_Win32Error">Win32Error</a> to <a href="T_Vanara_PInvoke_HRESULT">HRESULT</a>.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static explicit operator HRESULT (
	Win32Error error
)
```

**VB**<br />
``` VB
Public Shared Narrowing Operator CType ( 
	error As Win32Error
) As HRESULT
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinError/Win32Error.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>error</dt><dd>Type: <a href="T_Vanara_PInvoke_Win32Error">Vanara.PInvoke.Win32Error</a><br />The error.</dd></dl>

#### Return Value
Type: <a href="T_Vanara_PInvoke_HRESULT">HRESULT</a><br />The result of the conversion.

## See Also


#### Reference
<a href="T_Vanara_PInvoke_Win32Error">Win32Error Structure</a><br /><a href="Overload_Vanara_PInvoke_Win32Error_op_Explicit">Explicit Overload</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />