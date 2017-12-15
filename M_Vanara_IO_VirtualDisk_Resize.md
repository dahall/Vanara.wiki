# VirtualDisk.Resize Method (UInt64)
 

Resizes a virtual disk.

**Namespace:**&nbsp;<a href="N_Vanara_IO">Vanara.IO</a><br />**Assembly:**&nbsp;Vanara.SystemServices (in Vanara.SystemServices.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public void Resize(
	ulong newSize
)
```

**VB**<br />
``` VB
Public Sub Resize ( 
	newSize As ULong
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/System/VirtualDisk.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>newSize</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">System.UInt64</a><br />New size, in bytes, for the expansion request. Setting this value to '0' will shrink the disk to the smallest safe virtual size possible without truncating past any existing partitions.</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_IO_VirtualDisk">VirtualDisk Class</a><br /><a href="Overload_Vanara_IO_VirtualDisk_Resize">Resize Overload</a><br /><a href="N_Vanara_IO">Vanara.IO Namespace</a><br />