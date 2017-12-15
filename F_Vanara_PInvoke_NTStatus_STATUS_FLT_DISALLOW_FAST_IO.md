# NTStatus.STATUS_FLT_DISALLOW_FAST_IO Field
 

This is an internal error code used by the filter manager to determine if a fast I/O operation should be forced down the input/output request packet (IRP) path. Minifilters should never return this value.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public const uint STATUS_FLT_DISALLOW_FAST_IO = 3223060484
```

**VB**<br />
``` VB
Public Const STATUS_FLT_DISALLOW_FAST_IO As UInteger = 3223060484
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinError/NTStatus.cs" title="View the source code">View Source</a><br />

#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a>

## See Also


#### Reference
<a href="T_Vanara_PInvoke_NTStatus">NTStatus Structure</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />