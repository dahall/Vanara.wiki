# NTStatus.RtlNtStatusToDosError Method 
 

Converts the specified NTSTATUS code to its equivalent system error code.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static int RtlNtStatusToDosError(
	uint status
)
```

**VB**<br />
``` VB
Public Shared Function RtlNtStatusToDosError ( 
	status As UInteger
) As Integer
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinError/NTStatus.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>status</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The NTSTATUS code to be converted.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The function returns the corresponding system error code. ERROR_MR_MID_NOT_FOUND is returned when the specified NTSTATUS code does not have a corresponding system error code.

## See Also


#### Reference
<a href="T_Vanara_PInvoke_NTStatus">NTStatus Structure</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />