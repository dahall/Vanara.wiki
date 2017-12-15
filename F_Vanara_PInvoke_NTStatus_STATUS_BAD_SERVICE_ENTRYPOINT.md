# NTStatus.STATUS_BAD_SERVICE_ENTRYPOINT Field
 

{Invalid Service Callback Entrypoint} The %hs service is not written correctly. The stack pointer has been left in an inconsistent state. The callback entry point should be declared as WINAPI or STDCALL. Selecting OK will cause the service to continue operation. However, the service process might operate incorrectly.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public const uint STATUS_BAD_SERVICE_ENTRYPOINT = 3221226066
```

**VB**<br />
``` VB
Public Const STATUS_BAD_SERVICE_ENTRYPOINT As UInteger = 3221226066
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinError/NTStatus.cs" title="View the source code">View Source</a><br />

#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a>

## See Also


#### Reference
<a href="T_Vanara_PInvoke_NTStatus">NTStatus Structure</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />