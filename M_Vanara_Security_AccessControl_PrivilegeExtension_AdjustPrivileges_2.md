# PrivilegeExtension.AdjustPrivileges Method (AdvApi32.SafeTokenHandle, PrivilegeAndAttributes[])
 

\[Missing <summary> documentation for "M:Vanara.Security.AccessControl.PrivilegeExtension.AdjustPrivileges(Vanara.PInvoke.AdvApi32.SafeTokenHandle,Vanara.Security.AccessControl.PrivilegeAndAttributes[])"\]

**Namespace:**&nbsp;<a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl</a><br />**Assembly:**&nbsp;Vanara.Security (in Vanara.Security.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public static SafeCoTaskMemHandle AdjustPrivileges(
	this SafeTokenHandle hObj,
	params PrivilegeAndAttributes[] privileges
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function AdjustPrivileges ( 
	hObj As SafeTokenHandle,
	ParamArray privileges As PrivilegeAndAttributes()
) As SafeCoTaskMemHandle
```


#### Parameters
&nbsp;<dl><dt>hObj</dt><dd>Type: SafeTokenHandle<br />\[Missing <param name="hObj"/> documentation for "M:Vanara.Security.AccessControl.PrivilegeExtension.AdjustPrivileges(Vanara.PInvoke.AdvApi32.SafeTokenHandle,Vanara.Security.AccessControl.PrivilegeAndAttributes[])"\]</dd><dt>privileges</dt><dd>Type: <a href="T_Vanara_Security_AccessControl_PrivilegeAndAttributes">Vanara.Security.AccessControl.PrivilegeAndAttributes</a>[]<br />\[Missing <param name="privileges"/> documentation for "M:Vanara.Security.AccessControl.PrivilegeExtension.AdjustPrivileges(Vanara.PInvoke.AdvApi32.SafeTokenHandle,Vanara.Security.AccessControl.PrivilegeAndAttributes[])"\]</dd></dl>

#### Return Value
Type: <a href="T_Vanara_InteropServices_SafeCoTaskMemHandle">SafeCoTaskMemHandle</a><br />\[Missing <returns> documentation for "M:Vanara.Security.AccessControl.PrivilegeExtension.AdjustPrivileges(Vanara.PInvoke.AdvApi32.SafeTokenHandle,Vanara.Security.AccessControl.PrivilegeAndAttributes[])"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type SafeTokenHandle. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Vanara_Security_AccessControl_PrivilegeExtension">PrivilegeExtension Class</a><br /><a href="Overload_Vanara_Security_AccessControl_PrivilegeExtension_AdjustPrivileges">AdjustPrivileges Overload</a><br /><a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl Namespace</a><br />