# VirtualDisk.Create Method (String, UInt64, Boolean, FileSecurity)
 

Creates a virtual hard disk (VHD) image file, either using default parameters or using an existing VHD or physical disk.

**Namespace:**&nbsp;<a href="N_Vanara_IO">Vanara.IO</a><br />**Assembly:**&nbsp;Vanara.SystemServices (in Vanara.SystemServices.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static VirtualDisk Create(
	string path,
	ulong size,
	bool dynamic = true,
	FileSecurity access = null
)
```

**VB**<br />
``` VB
Public Shared Function Create ( 
	path As String,
	size As ULong,
	Optional dynamic As Boolean = true,
	Optional access As FileSecurity = Nothing
) As VirtualDisk
```

<a href="https://github.com/dahall/Vanara/blob/master/src/System/VirtualDisk.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>path</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A valid file path that represents the path to the new virtual disk image file.</dd><dt>size</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">System.UInt64</a><br />The maximum virtual size, in bytes, of the virtual disk object. Must be a multiple of 512.</dd><dt>dynamic (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`true` to grow the disk dynamically as content is added; `false` to pre-allocate all physical space necessary for the size of the virtual disk.</dd><dt>access (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/hdwe2zfh" target="_blank">System.Security.AccessControl.FileSecurity</a><br />An optional FileSecurity instance to apply to the attached virtual disk. If this parameter is `null`, the security descriptor of the virtual disk image file is used. Ensure that the security descriptor that AttachVirtualDisk applies to the attached virtual disk grants the write attributes permission for the user, or that the security descriptor of the virtual disk image file grants the write attributes permission for the user if you specify `null` for this parameter. If the security descriptor does not grant write attributes permission for a user, Shell displays the following error when the user accesses the attached virtual disk: The Recycle Bin is corrupted. Do you want to empty the Recycle Bin for this drive?</dd></dl>

#### Return Value
Type: <a href="T_Vanara_IO_VirtualDisk">VirtualDisk</a><br />If successful, returns a valid <a href="T_Vanara_IO_VirtualDisk">VirtualDisk</a> instance for the newly created virtual disk.

## See Also


#### Reference
<a href="T_Vanara_IO_VirtualDisk">VirtualDisk Class</a><br /><a href="Overload_Vanara_IO_VirtualDisk_Create">Create Overload</a><br /><a href="N_Vanara_IO">Vanara.IO Namespace</a><br />