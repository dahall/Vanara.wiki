# WIN32_FIND_DATA.ftLastWriteTime Field
 

A FILETIME structure. 
For a file, the structure specifies when the file was last written to, truncated, or overwritten, for example, when WriteFile or SetEndOfFile are used. The date and time are not updated when file attributes or security descriptors are changed.

For a directory, the structure specifies when the directory is created. If the underlying file system does not support last write time, this member is zero.


**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public FILETIME ftLastWriteTime
```

**VB**<br />
``` VB
Public ftLastWriteTime As FILETIME
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinBase/WIN32_FIND_DATA.cs" title="View the source code">View Source</a><br />

#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/sebaea1s" target="_blank">FILETIME</a>

## See Also


#### Reference
<a href="T_Vanara_PInvoke_WIN32_FIND_DATA">WIN32_FIND_DATA Class</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />