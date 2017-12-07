# HGlobalMemoryMethods.AllocSecureStringAnsi Property 
 

Gets the Ansi <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a> allocation method.

**Namespace:**&nbsp;<a href="N_Vanara_InteropServices">Vanara.InteropServices</a><br />**Assembly:**&nbsp;Vanara.Core (in Vanara.Core.dll) Version: 1.0.3

## Syntax

**C#**<br />
``` C#
public Func<SecureString, IntPtr> AllocSecureStringAnsi { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property AllocSecureStringAnsi As Func(Of SecureString, IntPtr)
	Get
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a>, <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>)

#### Implements
<a href="P_Vanara_InteropServices_IMemoryMethods_AllocSecureStringAnsi">IMemoryMethods.AllocSecureStringAnsi</a><br />

## See Also


#### Reference
<a href="T_Vanara_InteropServices_HGlobalMemoryMethods">HGlobalMemoryMethods Class</a><br /><a href="N_Vanara_InteropServices">Vanara.InteropServices Namespace</a><br />