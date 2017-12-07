# VirtualDisk.Open Method (String, VirtDisk.OPEN_VIRTUAL_DISK_FLAG, VirtDisk.OPEN_VIRTUAL_DISK_PARAMETERS, VirtDisk.VIRTUAL_DISK_ACCESS_MASK)
 

Creates an instance of a Virtual Disk from a file.

**Namespace:**&nbsp;<a href="N_Vanara_IO">Vanara.IO</a><br />**Assembly:**&nbsp;Vanara.SystemServices (in Vanara.SystemServices.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public static VirtualDisk Open(
	string path,
	OPEN_VIRTUAL_DISK_FLAG flags = OPEN_VIRTUAL_DISK_FLAG.OPEN_VIRTUAL_DISK_FLAG_NONE,
	OPEN_VIRTUAL_DISK_PARAMETERS param = null,
	VIRTUAL_DISK_ACCESS_MASK mask = VIRTUAL_DISK_ACCESS_MASK.VIRTUAL_DISK_ACCESS_NONE
)
```

**VB**<br />
``` VB
Public Shared Function Open ( 
	path As String,
	Optional flags As OPEN_VIRTUAL_DISK_FLAG = OPEN_VIRTUAL_DISK_FLAG.OPEN_VIRTUAL_DISK_FLAG_NONE,
	Optional param As OPEN_VIRTUAL_DISK_PARAMETERS = Nothing,
	Optional mask As VIRTUAL_DISK_ACCESS_MASK = VIRTUAL_DISK_ACCESS_MASK.VIRTUAL_DISK_ACCESS_NONE
) As VirtualDisk
```

<a href="https://github.com/dahall/Vanara/blob/master/src/System/VirtualDisk.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>path</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A valid path to the virtual disk image to open.</dd><dt>flags (Optional)</dt><dd>Type: OPEN_VIRTUAL_DISK_FLAG<br />A valid combination of values of the OPEN_VIRTUAL_DISK_FLAG enumeration.</dd><dt>param (Optional)</dt><dd>Type: OPEN_VIRTUAL_DISK_PARAMETERS<br />A valid OPEN_VIRTUAL_DISK_PARAMETERS structure.</dd><dt>mask (Optional)</dt><dd>Type: VIRTUAL_DISK_ACCESS_MASK<br />\[Missing <param name="mask"/> documentation for "M:Vanara.IO.VirtualDisk.Open(System.String,Vanara.PInvoke.VirtDisk.OPEN_VIRTUAL_DISK_FLAG,Vanara.PInvoke.VirtDisk.OPEN_VIRTUAL_DISK_PARAMETERS,Vanara.PInvoke.VirtDisk.VIRTUAL_DISK_ACCESS_MASK)"\]</dd></dl>

#### Return Value
Type: <a href="T_Vanara_IO_VirtualDisk">VirtualDisk</a><br />\[Missing <returns> documentation for "M:Vanara.IO.VirtualDisk.Open(System.String,Vanara.PInvoke.VirtDisk.OPEN_VIRTUAL_DISK_FLAG,Vanara.PInvoke.VirtDisk.OPEN_VIRTUAL_DISK_PARAMETERS,Vanara.PInvoke.VirtDisk.VIRTUAL_DISK_ACCESS_MASK)"\]

## See Also


#### Reference
<a href="T_Vanara_IO_VirtualDisk">VirtualDisk Class</a><br /><a href="Overload_Vanara_IO_VirtualDisk_Open">Open Overload</a><br /><a href="N_Vanara_IO">Vanara.IO Namespace</a><br />