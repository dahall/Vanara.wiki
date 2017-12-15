# HRESULT.Make Method (Boolean, HRESULT.FacilityCode, UInt32)
 

Creates a new <a href="T_Vanara_PInvoke_HRESULT">HRESULT</a> from provided values.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static HRESULT Make(
	bool severe,
	HRESULT.FacilityCode facility,
	uint code
)
```

**VB**<br />
``` VB
Public Shared Function Make ( 
	severe As Boolean,
	facility As HRESULT.FacilityCode,
	code As UInteger
) As HRESULT
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinError/HRESULT.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>severe</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if set to `false`, sets the severity bit to 1.</dd><dt>facility</dt><dd>Type: <a href="T_Vanara_PInvoke_HRESULT_FacilityCode">Vanara.PInvoke.HRESULT.FacilityCode</a><br />The facility.</dd><dt>code</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The code.</dd></dl>

#### Return Value
Type: <a href="T_Vanara_PInvoke_HRESULT">HRESULT</a><br />The resulting <a href="T_Vanara_PInvoke_HRESULT">HRESULT</a>.

## See Also


#### Reference
<a href="T_Vanara_PInvoke_HRESULT">HRESULT Structure</a><br /><a href="Overload_Vanara_PInvoke_HRESULT_Make">Make Overload</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />