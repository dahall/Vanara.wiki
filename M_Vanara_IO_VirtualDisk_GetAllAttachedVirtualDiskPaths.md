# VirtualDisk.GetAllAttachedVirtualDiskPaths Method 
 

Gets the list of all the loopback mounted virtual disks.

**Namespace:**&nbsp;<a href="N_Vanara_IO">Vanara.IO</a><br />**Assembly:**&nbsp;Vanara.SystemServices (in Vanara.SystemServices.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public static IEnumerable<string> GetAllAttachedVirtualDiskPaths()
```

**VB**<br />
``` VB
Public Shared Function GetAllAttachedVirtualDiskPaths As IEnumerable(Of String)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/System/VirtualDisk.cs" title="View the source code">View Source</a><br />

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />An enumeration of all the loopback mounted virtual disks physical paths.

## See Also


#### Reference
<a href="T_Vanara_IO_VirtualDisk">VirtualDisk Class</a><br /><a href="N_Vanara_IO">Vanara.IO Namespace</a><br />