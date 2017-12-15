# NTStatus.STATUS_PORT_ALREADY_SET Field
 

An attempt was made to set the DebugPort or ExceptionPort of a process, but a port already exists in the process, or an attempt was made to set the CompletionPort of a file but a port was already set in the file, or an attempt was made to set the associated completion port of an ALPC port but it is already set.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public const uint STATUS_PORT_ALREADY_SET = 3221225544
```

**VB**<br />
``` VB
Public Const STATUS_PORT_ALREADY_SET As UInteger = 3221225544
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinError/NTStatus.cs" title="View the source code">View Source</a><br />

#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a>

## See Also


#### Reference
<a href="T_Vanara_PInvoke_NTStatus">NTStatus Structure</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />