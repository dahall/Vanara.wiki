# SafeMemoryHandleExt(*TMem*).ToString Method (Int32, CharSet)
 

Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents this instance.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public string ToString(
	int len,
	CharSet charSet = CharSet.Unicode
)
```

**VB**<br />
``` VB
Public Function ToString ( 
	len As Integer,
	Optional charSet As CharSet = CharSet.Unicode
) As String
```


#### Parameters
&nbsp;<dl><dt>len</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The length.</dd><dt>charSet (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/aw448d0k" target="_blank">System.Runtime.InteropServices.CharSet</a><br />The character set of the string.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents this instance.

#### Implements
<a href="M_Vanara_InteropServices_ISafeMemoryHandle_ToString">ISafeMemoryHandle.ToString(Int32, CharSet)</a><br />

## See Also


#### Reference
<a href="T_Vanara_InteropServices_SafeMemoryHandleExt_1">SafeMemoryHandleExt(TMem) Class</a><br /><a href="Overload_Vanara_InteropServices_SafeMemoryHandleExt_1_ToString">ToString Overload</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />