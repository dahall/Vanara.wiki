# ProcessExtension.HasPrivilege Method 
 

Determines whether the specified privilege is had by the process.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.SystemServices (in Vanara.SystemServices.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static bool HasPrivilege(
	this Process process,
	SystemPrivilege priv
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function HasPrivilege ( 
	process As Process,
	priv As SystemPrivilege
) As Boolean
```

<a href="https://github.com/dahall/Vanara/blob/master/src/System/Extensions/ProcessExtension.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>process</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ccf1tfx0" target="_blank">System.Diagnostics.Process</a><br />The process.</dd><dt>priv</dt><dd>Type: <a href="T_Vanara_Security_AccessControl_SystemPrivilege">Vanara.Security.AccessControl.SystemPrivilege</a><br />The privilege.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the process has the specified privilege; otherwise, `false`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/ccf1tfx0" target="_blank">Process</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Vanara_Extensions_ProcessExtension">ProcessExtension Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />