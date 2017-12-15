# NTStatus.Make Method (NTStatus.SeverityLevel, Boolean, NTStatus.FacilityCode, UInt16)
 

Creates a new <a href="T_Vanara_PInvoke_NTStatus">NTStatus</a> from provided values.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static NTStatus Make(
	NTStatus.SeverityLevel severity,
	bool customerDefined,
	NTStatus.FacilityCode facility,
	ushort code
)
```

**VB**<br />
``` VB
Public Shared Function Make ( 
	severity As NTStatus.SeverityLevel,
	customerDefined As Boolean,
	facility As NTStatus.FacilityCode,
	code As UShort
) As NTStatus
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinError/NTStatus.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>severity</dt><dd>Type: <a href="T_Vanara_PInvoke_NTStatus_SeverityLevel">Vanara.PInvoke.NTStatus.SeverityLevel</a><br />The severity level.</dd><dt>customerDefined</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />The bit is set for customer-defined values and clear for Microsoft-defined values.</dd><dt>facility</dt><dd>Type: <a href="T_Vanara_PInvoke_NTStatus_FacilityCode">Vanara.PInvoke.NTStatus.FacilityCode</a><br />The facility.</dd><dt>code</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The code.</dd></dl>

#### Return Value
Type: <a href="T_Vanara_PInvoke_NTStatus">NTStatus</a><br />The resulting <a href="T_Vanara_PInvoke_NTStatus">NTStatus</a>.

## See Also


#### Reference
<a href="T_Vanara_PInvoke_NTStatus">NTStatus Structure</a><br /><a href="Overload_Vanara_PInvoke_NTStatus_Make">Make Overload</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />