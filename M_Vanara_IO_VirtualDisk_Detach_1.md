# VirtualDisk.Detach Method (String)
 

Detach a virtual disk that was previously attached with the ATTACH_VIRTUAL_DISK_FLAG_PERMANENT_LIFETIME flag or calling <a href="M_Vanara_IO_VirtualDisk_Attach">Attach(Boolean, Boolean, Boolean, FileSecurity)</a> and setting autoDetach to `false`.

**Namespace:**&nbsp;<a href="N_Vanara_IO">Vanara.IO</a><br />**Assembly:**&nbsp;Vanara.SystemServices (in Vanara.SystemServices.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static void Detach(
	string path
)
```

**VB**<br />
``` VB
Public Shared Sub Detach ( 
	path As String
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/System/VirtualDisk.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>path</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A valid path to the virtual disk image to detach.</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_IO_VirtualDisk">VirtualDisk Class</a><br /><a href="Overload_Vanara_IO_VirtualDisk_Detach">Detach Overload</a><br /><a href="N_Vanara_IO">Vanara.IO Namespace</a><br />