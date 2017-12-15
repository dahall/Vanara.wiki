# WIN32_FIND_DATA.ftLastAccessTime Field
 

A FILETIME structure. 
For a file, the structure specifies when the file was last read from, written to, or for executable files, run.

For a directory, the structure specifies when the directory is created. If the underlying file system does not support last access time, this member is zero.

On the FAT file system, the specified date for both files and directories is correct, but the time of day is always set to midnight.


**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public FILETIME ftLastAccessTime
```

**VB**<br />
``` VB
Public ftLastAccessTime As FILETIME
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinBase/WIN32_FIND_DATA.cs" title="View the source code">View Source</a><br />

#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/sebaea1s" target="_blank">FILETIME</a>

## See Also


#### Reference
<a href="T_Vanara_PInvoke_WIN32_FIND_DATA">WIN32_FIND_DATA Class</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />