# ProcessExtension.GetPrivileges Method 
 

Gets the privileges for this process.

**Namespace:**&nbsp;<a href="N_Vanara_Extensions">Vanara.Extensions</a><br />**Assembly:**&nbsp;Vanara.SystemServices (in Vanara.SystemServices.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static IEnumerable<PrivilegeAndAttributes> GetPrivileges(
	this Process process
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetPrivileges ( 
	process As Process
) As IEnumerable(Of PrivilegeAndAttributes)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/System/Extensions/ProcessExtension.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>process</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ccf1tfx0" target="_blank">System.Diagnostics.Process</a><br />The process.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_Vanara_Security_AccessControl_PrivilegeAndAttributes">PrivilegeAndAttributes</a>)<br />An enumeration of <a href="T_Vanara_Security_AccessControl_PrivilegeAndAttributes">PrivilegeAndAttributes</a> instances that include the process privileges and their associated attributes (enabled, disabled, removed, etc.).

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/ccf1tfx0" target="_blank">Process</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Vanara_Extensions_ProcessExtension">ProcessExtension Class</a><br /><a href="N_Vanara_Extensions">Vanara.Extensions Namespace</a><br />