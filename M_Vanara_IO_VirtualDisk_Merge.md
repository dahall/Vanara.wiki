# VirtualDisk.Merge Method 
 

Merges a child virtual hard disk (VHD) in a differencing chain with parent disks in the chain.

**Namespace:**&nbsp;<a href="N_Vanara_IO">Vanara.IO</a><br />**Assembly:**&nbsp;Vanara.SystemServices (in Vanara.SystemServices.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public void Merge(
	uint sourceDepth,
	uint targetDepth
)
```

**VB**<br />
``` VB
Public Sub Merge ( 
	sourceDepth As UInteger,
	targetDepth As UInteger
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/System/VirtualDisk.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>sourceDepth</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />Depth from the leaf from which to begin the merge. The leaf is at depth 1.</dd><dt>targetDepth</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />Depth from the leaf to target the merge. The leaf is at depth 1.</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_IO_VirtualDisk">VirtualDisk Class</a><br /><a href="N_Vanara_IO">Vanara.IO Namespace</a><br />