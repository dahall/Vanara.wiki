# SafeMemoryHandleExt(*TMem*).ToStringEnum Method (CharSet, Int32)
 

Gets an enumerated list of strings from a block of unmanaged memory where each string is separated by a single '\0' character and is terminated by two '\0' characters.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public IEnumerable<string> ToStringEnum(
	CharSet charSet = CharSet.Auto,
	int prefixBytes = 0
)
```

**VB**<br />
``` VB
Public Function ToStringEnum ( 
	Optional charSet As CharSet = CharSet.Auto,
	Optional prefixBytes As Integer = 0
) As IEnumerable(Of String)
```


#### Parameters
&nbsp;<dl><dt>charSet (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/aw448d0k" target="_blank">System.Runtime.InteropServices.CharSet</a><br />The character set of the strings.</dd><dt>prefixBytes (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of bytes preceding the array of string pointers.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />An enumerated list of strings.

#### Implements
<a href="M_Vanara_InteropServices_ISafeMemoryHandle_ToStringEnum_1">ISafeMemoryHandle.ToStringEnum(CharSet, Int32)</a><br />

## See Also


#### Reference
<a href="T_Vanara_InteropServices_SafeMemoryHandleExt_1">SafeMemoryHandleExt(TMem) Class</a><br /><a href="Overload_Vanara_InteropServices_SafeMemoryHandleExt_1_ToStringEnum">ToStringEnum Overload</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />