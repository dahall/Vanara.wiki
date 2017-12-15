# ProcessExtension.GetIntegrityLevel Method 
 

The function gets the integrity level of the current process. Integrity level is only available on Windows Vista and newer operating systems, thus GetProcessIntegrityLevel throws an exception if it is called on systems prior to Windows Vista.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.SystemServices (in Vanara.SystemServices.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static ProcessIntegrityLevel GetIntegrityLevel(
	this Process p
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetIntegrityLevel ( 
	p As Process
) As ProcessIntegrityLevel
```

<a href="https://github.com/dahall/Vanara/blob/master/src/System/Extensions/ProcessExtension.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>p</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ccf1tfx0" target="_blank">System.Diagnostics.Process</a><br />\[Missing <param name="p"/> documentation for "M:Vanara.Extensions.ProcessExtension.GetIntegrityLevel(System.Diagnostics.Process)"\]</dd></dl>

#### Return Value
Type: <a href="T_Vanara_Extensions_ProcessIntegrityLevel">ProcessIntegrityLevel</a><br />Returns the integrity level of the current process.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/ccf1tfx0" target="_blank">Process</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/tac3tbxc" target="_blank">Win32Exception</a></td><td>When any native Windows API call fails, the function throws a Win32Exception with the last error code.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*p* must be a valid <a href="http://msdn2.microsoft.com/en-us/library/ccf1tfx0" target="_blank">Process</a>.</td></tr></table>

## See Also


#### Reference
<a href="T_Vanara_Extensions_ProcessExtension">ProcessExtension Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />