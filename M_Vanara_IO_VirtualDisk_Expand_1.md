# VirtualDisk.Expand Method (UInt64, CancellationToken, IProgress(Int32))
 

Increases the size of a fixed or dynamic virtual hard disk (VHD).

**Namespace:**&nbsp;<a href="N_Vanara_IO">Vanara.IO</a><br />**Assembly:**&nbsp;Vanara.SystemServices (in Vanara.SystemServices.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public Task<bool> Expand(
	ulong newSize,
	CancellationToken cancellationToken,
	IProgress<int> progress
)
```

**VB**<br />
``` VB
Public Function Expand ( 
	newSize As ULong,
	cancellationToken As CancellationToken,
	progress As IProgress(Of Integer)
) As Task(Of Boolean)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/System/VirtualDisk.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>newSize</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">System.UInt64</a><br />New size, in bytes, for the expansion request.</dd><dt>cancellationToken</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />A cancellation token that can be used to cancel the operation. This value can be `null` to disable cancellation.</dd><dt>progress</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/hh138298" target="_blank">System.IProgress</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />A class that implements <a href="http://msdn2.microsoft.com/en-us/library/hh138298" target="_blank">IProgress(T)</a> that can be used to report on progress. This value can be `null` to disable progress reporting.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)<br />`true` if operation completed without error or cancellation; `false` otherwise.

## See Also


#### Reference
<a href="T_Vanara_IO_VirtualDisk">VirtualDisk Class</a><br /><a href="Overload_Vanara_IO_VirtualDisk_Expand">Expand Overload</a><br /><a href="N_Vanara_IO">Vanara.IO Namespace</a><br />