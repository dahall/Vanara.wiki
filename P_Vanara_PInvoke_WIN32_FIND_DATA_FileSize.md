# WIN32_FIND_DATA.FileSize Property 
 

Gets the size of the file, combining <a href="F_Vanara_PInvoke_WIN32_FIND_DATA_nFileSizeLow">nFileSizeLow</a> and <a href="F_Vanara_PInvoke_WIN32_FIND_DATA_nFileSizeHigh">nFileSizeHigh</a>.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public ulong FileSize { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property FileSize As ULong
	Get
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinBase/WIN32_FIND_DATA.cs" title="View the source code">View Source</a><br />

#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">UInt64</a><br />The size of the file.

## See Also


#### Reference
<a href="T_Vanara_PInvoke_WIN32_FIND_DATA">WIN32_FIND_DATA Class</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />