# HRESULT.GetFacility Method 
 

Gets the facility value from a 32-bit value.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static HRESULT.FacilityCode GetFacility(
	int hresult
)
```

**VB**<br />
``` VB
Public Shared Function GetFacility ( 
	hresult As Integer
) As HRESULT.FacilityCode
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinError/HRESULT.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>hresult</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The 32-bit raw HRESULT value.</dd></dl>

#### Return Value
Type: <a href="T_Vanara_PInvoke_HRESULT_FacilityCode">HRESULT.FacilityCode</a><br />The facility value (bits 16-26).

## See Also


#### Reference
<a href="T_Vanara_PInvoke_HRESULT">HRESULT Structure</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />