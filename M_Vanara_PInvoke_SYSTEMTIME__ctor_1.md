# SYSTEMTIME Constructor (UInt16, UInt16, UInt16, UInt16, UInt16, UInt16, UInt16)
 

Initializes a new instance of the <a href="T_Vanara_PInvoke_SYSTEMTIME">SYSTEMTIME</a> struct.

**Namespace:**&nbsp;<a href="N_Vanara_PInvoke">Vanara.PInvoke</a><br />**Assembly:**&nbsp;Vanara.PInvoke.Shared (in Vanara.PInvoke.Shared.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public SYSTEMTIME(
	ushort year,
	ushort month,
	ushort day,
	ushort hour = 0,
	ushort minute = 0,
	ushort second = 0,
	ushort millisecond = 0
)
```

**VB**<br />
``` VB
Public Sub New ( 
	year As UShort,
	month As UShort,
	day As UShort,
	Optional hour As UShort = 0,
	Optional minute As UShort = 0,
	Optional second As UShort = 0,
	Optional millisecond As UShort = 0
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/PInvoke/Shared/WinBase/SYSTEMTIME.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>year</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The year. The valid values for this member are 1601 through 30827.</dd><dt>month</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The month. This member can be one of the following values.
&nbsp;<table><tr><th>Value</th><th>Meaning</th></tr><tr><td>1</td><td>January</td></tr><tr><td>2</td><td>February</td></tr><tr><td>3</td><td>March</td></tr><tr><td>4</td><td>April</td></tr><tr><td>5</td><td>May</td></tr><tr><td>6</td><td>June</td></tr><tr><td>7</td><td>July</td></tr><tr><td>8</td><td>August</td></tr><tr><td>9</td><td>September</td></tr><tr><td>10</td><td>October</td></tr><tr><td>11</td><td>November</td></tr><tr><td>12</td><td>December</td></tr></table></dd><dt>day</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The day of the month. The valid values for this member are 1 through 31.</dd><dt>hour (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The hour. The valid values for this member are 0 through 23.</dd><dt>minute (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The minute. The valid values for this member are 0 through 59.</dd><dt>second (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The second. The valid values for this member are 0 through 59.</dd><dt>millisecond (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The millisecond. The valid values for this member are 0 through 999.</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_PInvoke_SYSTEMTIME">SYSTEMTIME Structure</a><br /><a href="Overload_Vanara_PInvoke_SYSTEMTIME__ctor">SYSTEMTIME Overload</a><br /><a href="N_Vanara_PInvoke">Vanara.PInvoke Namespace</a><br />