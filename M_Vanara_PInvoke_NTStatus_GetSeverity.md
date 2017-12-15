# NTStatus.GetSeverity Method 
 

Gets the severity value from a 32-bit value.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static NTStatus.SeverityLevel GetSeverity(
	uint ntstatus
)
```

**VB**<br />
``` VB
Public Shared Function GetSeverity ( 
	ntstatus As UInteger
) As NTStatus.SeverityLevel
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinError/NTStatus.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>ntstatus</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The 32-bit raw NTStatus value.</dd></dl>

#### Return Value
Type: <a href="T_Vanara_PInvoke_NTStatus_SeverityLevel">NTStatus.SeverityLevel</a><br />The severity value (bit 31).

## See Also


#### Reference
<a href="T_Vanara_PInvoke_NTStatus">NTStatus Structure</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />