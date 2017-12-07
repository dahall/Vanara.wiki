# WindowsImpersonatedIdentity Constructor (WindowsIdentity)
 

Starts the impersonation with the given <a href="http://msdn2.microsoft.com/en-us/library/e599ywa6" target="_blank">WindowsIdentity</a>. Please note that the account that instantiates this class needs to have the 'Act as part of operating system' privilege set.

**Namespace:**&nbsp;<a href="N_Vanara_Security_Principal">Vanara.Security.Principal</a><br />**Assembly:**&nbsp;Vanara.Security (in Vanara.Security.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public WindowsImpersonatedIdentity(
	WindowsIdentity identityToImpersonate
)
```

**VB**<br />
``` VB
Public Sub New ( 
	identityToImpersonate As WindowsIdentity
)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Security/Principal/WindowsImpersonatedIdentity.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>identityToImpersonate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e599ywa6" target="_blank">System.Security.Principal.WindowsIdentity</a><br />The identity to impersonate.</dd></dl>

## See Also


#### Reference
<a href="T_Vanara_Security_Principal_WindowsImpersonatedIdentity">WindowsImpersonatedIdentity Class</a><br /><a href="Overload_Vanara_Security_Principal_WindowsImpersonatedIdentity__ctor">WindowsImpersonatedIdentity Overload</a><br /><a href="N_Vanara_Security_Principal">Vanara.Security.Principal Namespace</a><br />