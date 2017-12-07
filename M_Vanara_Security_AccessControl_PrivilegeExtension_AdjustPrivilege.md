# PrivilegeExtension.AdjustPrivilege Method 
 

\[Missing <summary> documentation for "M:Vanara.Security.AccessControl.PrivilegeExtension.AdjustPrivilege(Vanara.PInvoke.AdvApi32.SafeTokenHandle,Vanara.Security.AccessControl.SystemPrivilege,Vanara.PInvoke.AdvApi32.PrivilegeAttributes)"\]

**Namespace:**&nbsp;<a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl</a><br />**Assembly:**&nbsp;Vanara.Security (in Vanara.Security.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public static SafeCoTaskMemHandle AdjustPrivilege(
	this SafeTokenHandle hObj,
	SystemPrivilege priv,
	PrivilegeAttributes attr
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function AdjustPrivilege ( 
	hObj As SafeTokenHandle,
	priv As SystemPrivilege,
	attr As PrivilegeAttributes
) As SafeCoTaskMemHandle
```


#### Parameters
&nbsp;<dl><dt>hObj</dt><dd>Type: SafeTokenHandle<br />\[Missing <param name="hObj"/> documentation for "M:Vanara.Security.AccessControl.PrivilegeExtension.AdjustPrivilege(Vanara.PInvoke.AdvApi32.SafeTokenHandle,Vanara.Security.AccessControl.SystemPrivilege,Vanara.PInvoke.AdvApi32.PrivilegeAttributes)"\]</dd><dt>priv</dt><dd>Type: <a href="T_Vanara_Security_AccessControl_SystemPrivilege">Vanara.Security.AccessControl.SystemPrivilege</a><br />\[Missing <param name="priv"/> documentation for "M:Vanara.Security.AccessControl.PrivilegeExtension.AdjustPrivilege(Vanara.PInvoke.AdvApi32.SafeTokenHandle,Vanara.Security.AccessControl.SystemPrivilege,Vanara.PInvoke.AdvApi32.PrivilegeAttributes)"\]</dd><dt>attr</dt><dd>Type: PrivilegeAttributes<br />\[Missing <param name="attr"/> documentation for "M:Vanara.Security.AccessControl.PrivilegeExtension.AdjustPrivilege(Vanara.PInvoke.AdvApi32.SafeTokenHandle,Vanara.Security.AccessControl.SystemPrivilege,Vanara.PInvoke.AdvApi32.PrivilegeAttributes)"\]</dd></dl>

#### Return Value
Type: <a href="T_Vanara_InteropServices_SafeCoTaskMemHandle">SafeCoTaskMemHandle</a><br />\[Missing <returns> documentation for "M:Vanara.Security.AccessControl.PrivilegeExtension.AdjustPrivilege(Vanara.PInvoke.AdvApi32.SafeTokenHandle,Vanara.Security.AccessControl.SystemPrivilege,Vanara.PInvoke.AdvApi32.PrivilegeAttributes)"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type SafeTokenHandle. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Vanara_Security_AccessControl_PrivilegeExtension">PrivilegeExtension Class</a><br /><a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl Namespace</a><br />