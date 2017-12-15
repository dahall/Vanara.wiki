# Win32Error.CompareTo Method (Win32Error)
 

Compares the current object with another object of the same type.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public int CompareTo(
	Win32Error other
)
```

**VB**<br />
``` VB
Public Function CompareTo ( 
	other As Win32Error
) As Integer
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinError/Win32Error.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_Vanara_PInvoke_Win32Error">Vanara.PInvoke.Win32Error</a><br />An object to compare with this object.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />A value that indicates the relative order of the objects being compared. The return value has the following meanings: Value Meaning Less than zero This object is less than the *other* parameter.Zero This object is equal to *other*. Greater than zero This object is greater than *other*.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/43hc6wht" target="_blank">IComparable(T).CompareTo(T)</a><br />

## See Also


#### Reference
<a href="T_Vanara_PInvoke_Win32Error">Win32Error Structure</a><br /><a href="Overload_Vanara_PInvoke_Win32Error_CompareTo">CompareTo Overload</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />