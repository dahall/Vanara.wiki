# SystemSecurity.GetAvailableCAPIDs Method 
 

Gets an enumeration of central access policies (CAPs) identifiers (CAPIDs) of all the CAPs applied on this system.

**Namespace:**&nbsp;<a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl</a><br />**Assembly:**&nbsp;Vanara.Security (in Vanara.Security.dll) Version: 1.0.4

## Syntax

**C#**<br />
``` C#
public IEnumerable<SecurityIdentifier> GetAvailableCAPIDs()
```

**VB**<br />
``` VB
Public Function GetAvailableCAPIDs As IEnumerable(Of SecurityIdentifier)
```

<a href="https://github.com/dahall/Vanara/blob/master/src/Security/AccessControl/SystemSecurity.cs" title="View the source code">View Source</a><br />

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/s0wwwkby" target="_blank">SecurityIdentifier</a>)<br />An enumeration of CAPIDs.

## See Also


#### Reference
<a href="T_Vanara_Security_AccessControl_SystemSecurity">SystemSecurity Class</a><br /><a href="N_Vanara_Security_AccessControl">Vanara.Security.AccessControl Namespace</a><br />