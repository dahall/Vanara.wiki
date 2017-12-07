# VirtualDisk.Create Method (String, VirtDisk.CREATE_VIRTUAL_DISK_PARAMETERS, VirtDisk.CREATE_VIRTUAL_DISK_FLAG, VirtDisk.VIRTUAL_DISK_ACCESS_MASK, IntPtr)
 

Creates a virtual hard disk (VHD) image file.

**Namespace:**&nbsp;<a href="N_Vanara_IO">Vanara.IO</a><br />**Assembly:**&nbsp;Vanara.SystemServices (in Vanara.SystemServices.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public static VirtualDisk Create(
	string path,
	ref CREATE_VIRTUAL_DISK_PARAMETERS param,
	CREATE_VIRTUAL_DISK_FLAG flags = CREATE_VIRTUAL_DISK_FLAG.CREATE_VIRTUAL_DISK_FLAG_NONE,
	VIRTUAL_DISK_ACCESS_MASK mask = VIRTUAL_DISK_ACCESS_MASK.VIRTUAL_DISK_ACCESS_NONE,
	IntPtr securityDescriptor = null
)
```

**VB**<br />
``` VB
Public Shared Function Create ( 
	path As String,
	ByRef param As CREATE_VIRTUAL_DISK_PARAMETERS,
	Optional flags As CREATE_VIRTUAL_DISK_FLAG = CREATE_VIRTUAL_DISK_FLAG.CREATE_VIRTUAL_DISK_FLAG_NONE,
	Optional mask As VIRTUAL_DISK_ACCESS_MASK = VIRTUAL_DISK_ACCESS_MASK.VIRTUAL_DISK_ACCESS_NONE,
	Optional securityDescriptor As IntPtr = Nothing
) As VirtualDisk
```

<a href="https://github.com/dahall/Vanara/blob/master/src/System/VirtualDisk.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>path</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A valid file path that represents the path to the new virtual disk image file.</dd><dt>param</dt><dd>Type: CREATE_VIRTUAL_DISK_PARAMETERS<br />A reference to a valid CREATE_VIRTUAL_DISK_PARAMETERS structure that contains creation parameter data.</dd><dt>flags (Optional)</dt><dd>Type: CREATE_VIRTUAL_DISK_FLAG<br />Creation flags, which must be a valid combination of the CREATE_VIRTUAL_DISK_FLAG enumeration.</dd><dt>mask (Optional)</dt><dd>Type: VIRTUAL_DISK_ACCESS_MASK<br />The VIRTUAL_DISK_ACCESS_MASK value to use when opening the newly created virtual disk file.</dd><dt>securityDescriptor (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />An optional pointer to a SECURITY_DESCRIPTOR to apply to the virtual disk image file. If this parameter is IntPtr.Zero, the parent directory's security descriptor will be used.</dd></dl>

#### Return Value
Type: <a href="T_Vanara_IO_VirtualDisk">VirtualDisk</a><br />If successful, returns a valid <a href="T_Vanara_IO_VirtualDisk">VirtualDisk</a> instance for the newly created virtual disk.

## See Also


#### Reference
<a href="T_Vanara_IO_VirtualDisk">VirtualDisk Class</a><br /><a href="Overload_Vanara_IO_VirtualDisk_Create">Create Overload</a><br /><a href="N_Vanara_IO">Vanara.IO Namespace</a><br />