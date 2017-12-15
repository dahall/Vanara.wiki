# ProcessExtension.DisablePrivilege Method 
 

\[Missing <summary> documentation for "M:Vanara.Extensions.ProcessExtension.DisablePrivilege(System.Diagnostics.Process,Vanara.Security.AccessControl.SystemPrivilege)"\]

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.SystemServices (in Vanara.SystemServices.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static void DisablePrivilege(
	this Process process,
	SystemPrivilege privilege
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub DisablePrivilege ( 
	process As Process,
	privilege As SystemPrivilege
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/System/Extensions/ProcessExtension.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>process</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ccf1tfx0" target="_blank">System.Diagnostics.Process</a><br />\[Missing <param name="process"/> documentation for "M:Vanara.Extensions.ProcessExtension.DisablePrivilege(System.Diagnostics.Process,Vanara.Security.AccessControl.SystemPrivilege)"\]</dd><dt>privilege</dt><dd>Type: <a href="T_Vanara_Security_AccessControl_SystemPrivilege">Vanara.Security.AccessControl.SystemPrivilege</a><br />\[Missing <param name="privilege"/> documentation for "M:Vanara.Extensions.ProcessExtension.DisablePrivilege(System.Diagnostics.Process,Vanara.Security.AccessControl.SystemPrivilege)"\]</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/ccf1tfx0" target="_blank">Process</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Vanara_Extensions_ProcessExtension">ProcessExtension Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />