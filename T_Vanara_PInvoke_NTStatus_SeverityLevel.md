# NTStatus.SeverityLevel Enumeration
 

A value indicating the severity of an <a href="T_Vanara_PInvoke_NTStatus">NTStatus</a> value (bits 30-31).

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public enum SeverityLevel
```

**VB**<br />
``` VB
Public Enumeration SeverityLevel
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinError/NTStatus.cs" title="View the source code">View Source</a><br />

## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Vanara.PInvoke.NTStatus.SeverityLevel.STATUS_SEVERITY_SUCCESS">**STATUS_SEVERITY_SUCCESS**</td><td>0</td><td>Indicates a successful NTSTATUS value, such as STATUS_SUCCESS, or the value IO_ERR_RETRY_SUCCEEDED in error log packets.</td></tr><tr><td /><td target="F:Vanara.PInvoke.NTStatus.SeverityLevel.STATUS_SEVERITY_INFORMATIONAL">**STATUS_SEVERITY_INFORMATIONAL**</td><td>1</td><td>Indicates an informational NTSTATUS value, such as STATUS_SERIAL_MORE_WRITES.</td></tr><tr><td /><td target="F:Vanara.PInvoke.NTStatus.SeverityLevel.STATUS_SEVERITY_WARNING">**STATUS_SEVERITY_WARNING**</td><td>2</td><td>Indicates a warning NTSTATUS value, such as STATUS_DEVICE_PAPER_EMPTY.</td></tr><tr><td /><td target="F:Vanara.PInvoke.NTStatus.SeverityLevel.STATUS_SEVERITY_ERROR">**STATUS_SEVERITY_ERROR**</td><td>3</td><td>Indicates an error NTSTATUS value, such as STATUS_INSUFFICIENT_RESOURCES for a FinalStatus value or IO_ERR_CONFIGURATION_ERROR for an ErrorCode value in error log packets.</td></tr></table>

## See Also


#### Reference
<a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />