# Win32Error.ERROR_FT_READ_RECOVERY_FROM_BACKUP Field
 

{Redundant Read} To satisfy a read request, the NT fault-tolerant file system successfully read the requested data from a redundant copy. This was done because the file system encountered a failure on a member of the fault-tolerant volume, but it was unable to reassign the failing area of the device.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public const int ERROR_FT_READ_RECOVERY_FROM_BACKUP = 704
```

**VB**<br />
``` VB
Public Const ERROR_FT_READ_RECOVERY_FROM_BACKUP As Integer = 704
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinError/Win32Error.cs" title="View the source code">View Source</a><br />

#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## See Also


#### Reference
<a href="T_Vanara_PInvoke_Win32Error">Win32Error Structure</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />