# WIN32_FIND_DATA.nFileSizeHigh Field
 

The high-order DWORD value of the file size, in bytes. 
This value is zero unless the file size is greater than MAXDWORD.

The size of the file is equal to (nFileSizeHigh * (MAXDWORD+1)) + nFileSizeLow.


**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public uint nFileSizeHigh
```

**VB**<br />
``` VB
Public nFileSizeHigh As UInteger
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinBase/WIN32_FIND_DATA.cs" title="View the source code">View Source</a><br />

#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a>

## See Also


#### Reference
<a href="T_Vanara_PInvoke_WIN32_FIND_DATA">WIN32_FIND_DATA Class</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />