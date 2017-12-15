# Win32Error.ERROR_INCOMPATIBLE_SERVICE_SID_TYPE Field
 

The service start failed because one or more services in the same process have an incompatible service SID type setting. A service with a restricted service SID type can only coexist in the same process with other services with a restricted SID type.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public const int ERROR_INCOMPATIBLE_SERVICE_SID_TYPE = 1290
```

**VB**<br />
``` VB
Public Const ERROR_INCOMPATIBLE_SERVICE_SID_TYPE As Integer = 1290
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinError/Win32Error.cs" title="View the source code">View Source</a><br />

#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## See Also


#### Reference
<a href="T_Vanara_PInvoke_Win32Error">Win32Error Structure</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />