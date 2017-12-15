# Win32Error.ERROR_DS_DRA_INCOMPATIBLE_PARTIAL_SET Field
 

A synchronization attempt failed because the destination DC is currently waiting to synchronize new partial attributes from the source. This condition is normal if a recent schema change modified the partial attribute set. The destination partial attribute set is not a subset of the source partial attribute set.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public const int ERROR_DS_DRA_INCOMPATIBLE_PARTIAL_SET = 8464
```

**VB**<br />
``` VB
Public Const ERROR_DS_DRA_INCOMPATIBLE_PARTIAL_SET As Integer = 8464
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinError/Win32Error.cs" title="View the source code">View Source</a><br />

#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## See Also


#### Reference
<a href="T_Vanara_PInvoke_Win32Error">Win32Error Structure</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />