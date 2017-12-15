# PrivilegeExtension.GetPrivilege Method 
 

\[Missing <summary> documentation for "M:Vanara.Security.AccessControl.PrivilegeExtension.GetPrivilege(Vanara.PInvoke.AdvApi32.LUID,System.String)"\]

**Namespace:**&nbsp;<a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl</a><br />**Assembly:**&nbsp;Vanara.Security (in Vanara.Security.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public static SystemPrivilege GetPrivilege(
	this LUID luid,
	string systemName = null
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetPrivilege ( 
	luid As LUID,
	Optional systemName As String = Nothing
) As SystemPrivilege
```


#### Parameters
&nbsp;<dl><dt>luid</dt><dd>Type: LUID<br />\[Missing <param name="luid"/> documentation for "M:Vanara.Security.AccessControl.PrivilegeExtension.GetPrivilege(Vanara.PInvoke.AdvApi32.LUID,System.String)"\]</dd><dt>systemName (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="systemName"/> documentation for "M:Vanara.Security.AccessControl.PrivilegeExtension.GetPrivilege(Vanara.PInvoke.AdvApi32.LUID,System.String)"\]</dd></dl>

#### Return Value
Type: <a href="T_Vanara_Security_AccessControl_SystemPrivilege">SystemPrivilege</a><br />\[Missing <returns> documentation for "M:Vanara.Security.AccessControl.PrivilegeExtension.GetPrivilege(Vanara.PInvoke.AdvApi32.LUID,System.String)"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type LUID. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Vanara_Security_AccessControl_PrivilegeExtension">PrivilegeExtension Class</a><br /><a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl Namespace</a><br />