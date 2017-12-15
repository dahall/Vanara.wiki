# Win32Error.ERROR_RXACT_COMMIT_NECESSARY Field
 

This warning level status indicates that the transaction state already exists for the registry subtree, but that a transaction commit was previously aborted. The commit has NOT been completed, but it has not been rolled back either (so it can still be committed if desired).

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public const int ERROR_RXACT_COMMIT_NECESSARY = 678
```

**VB**<br />
``` VB
Public Const ERROR_RXACT_COMMIT_NECESSARY As Integer = 678
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinError/Win32Error.cs" title="View the source code">View Source</a><br />

#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## See Also


#### Reference
<a href="T_Vanara_PInvoke_Win32Error">Win32Error Structure</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />