# VirtualDisk.CreateFromSource Method (String, String)
 

Creates a virtual hard disk (VHD) image file, either using default parameters or using an existing VHD or physical disk.

**Namespace:**&nbsp;<a href="N_Vanara_IO">Vanara.IO</a><br />**Assembly:**&nbsp;Vanara.SystemServices (in Vanara.SystemServices.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static VirtualDisk CreateFromSource(
	string path,
	string sourcePath
)
```

**VB**<br />
``` VB
Public Shared Function CreateFromSource ( 
	path As String,
	sourcePath As String
) As VirtualDisk
```

<a href="https://github.com/dahall/Vanara/blob/master/src/System/VirtualDisk.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>path</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A valid file path that represents the path to the new virtual disk image file.</dd><dt>sourcePath</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A fully qualified path to pre-populate the new virtual disk object with block data from an existing disk. This path may refer to a virtual disk or a physical disk.</dd></dl>

#### Return Value
Type: <a href="T_Vanara_IO_VirtualDisk">VirtualDisk</a><br />If successful, returns a valid <a href="T_Vanara_IO_VirtualDisk">VirtualDisk</a> instance for the newly created virtual disk.

## See Also


#### Reference
<a href="T_Vanara_IO_VirtualDisk">VirtualDisk Class</a><br /><a href="Overload_Vanara_IO_VirtualDisk_CreateFromSource">CreateFromSource Overload</a><br /><a href="N_Vanara_IO">Vanara.IO Namespace</a><br />