# SafeMemoryHandleExt(*TMem*).ToStringEnum Method (Int32, CharSet, Int32)
 

Returns an enumeration of strings from memory where each string is pointed to by a preceding list of pointers of length *count*.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public IEnumerable<string> ToStringEnum(
	int count,
	CharSet charSet = CharSet.Auto,
	int prefixBytes = 0
)
```

**VB**<br />
``` VB
Public Function ToStringEnum ( 
	count As Integer,
	Optional charSet As CharSet = CharSet.Auto,
	Optional prefixBytes As Integer = 0
) As IEnumerable(Of String)
```


#### Parameters
&nbsp;<dl><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The count of expected strings.</dd><dt>charSet (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/aw448d0k" target="_blank">System.Runtime.InteropServices.CharSet</a><br />The character set of the strings.</dd><dt>prefixBytes (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of bytes preceding the array of string pointers.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />Enumeration of strings.

#### Implements
<a href="M_Vanara_InteropServices_ISafeMemoryHandle_ToStringEnum">ISafeMemoryHandle.ToStringEnum(Int32, CharSet, Int32)</a><br />

## See Also


#### Reference
<a href="T_Vanara_InteropServices_SafeMemoryHandleExt_1">SafeMemoryHandleExt(TMem) Class</a><br /><a href="Overload_Vanara_InteropServices_SafeMemoryHandleExt_1_ToStringEnum">ToStringEnum Overload</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />