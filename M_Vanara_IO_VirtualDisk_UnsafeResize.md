# VirtualDisk.UnsafeResize Method 
 

Resizes a virtual disk without checking the virtual disk's partition table to ensure that this truncation is safe.
&nbsp;<table><tr><th>![Caution](media/AlertCaution.png) Caution</th></tr><tr><td>This method can cause unrecoverable data loss; use with care.</td></tr></table>&nbsp;
**Namespace:**&nbsp;<a href="N_Vanara_IO">Vanara.IO</a><br />**Assembly:**&nbsp;Vanara.SystemServices (in Vanara.SystemServices.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public void UnsafeResize(
	ulong newSize
)
```

**VB**<br />
``` VB
Public Sub UnsafeResize ( 
	newSize As ULong
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/System/VirtualDisk.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>newSize</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">System.UInt64</a><br />New size, in bytes, for the expansion request.</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_IO_VirtualDisk">VirtualDisk Class</a><br /><a href="N_Vanara_IO">Vanara.IO Namespace</a><br />