# SafeMemoryHandle(*TMem*).ReleaseHandle Method 
 

When overridden in a derived class, executes the code required to free the handle.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
protected override bool ReleaseHandle()
```

**VB**<br />
``` VB
Protected Overrides Function ReleaseHandle As Boolean
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Core/InteropServices/SafeMemoryHandle.cs" title="View the source code">View Source</a><br />

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the handle is released successfully; otherwise, in the event of a catastrophic failure, false. In this case, it generates a releaseHandleFailed MDA Managed Debugging Assistant.

## See Also


#### Reference
<a href="T_Vanara_InteropServices_SafeMemoryHandle_1">SafeMemoryHandle(TMem) Class</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />